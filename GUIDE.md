# A guide to Zymail

What the [README](README.md) leaves out. The whole interface is in [`src/zymail/mail.sz`](src/zymail/mail.sz),
[`src/zymail/smtp.sz`](src/zymail/smtp.sz) and [`src/zymail/dkim.sz`](src/zymail/dkim.sz).

## A message

| `Mail` | |
|---|---|
| `sender`, `to`, `cc`, `reply_to` | `%Mail.Address{email:, name:}`, one or a list |
| `bcc` | receives it, and appears nowhere in it |
| `subject`, `text`, `html` | any Unicode text; with both bodies the reader chooses |
| `attachments` | `%Mail.Attachment{name:, content:, content_type:, inline_id:}` |
| `headers` | more fields, as `{"List-Unsubscribe", "<https://example.com/leave>"}` |
| `date`, `message_id` | made for you unless given |

- `content` is `{:bytes, bytes}` or `{:file, path}`. A file is read in parts while it is sent. If
  its size changes after `prepare`, the message is not sent.
- `inline_id: "logo"` lets the HTML show the image with `<img src="cid:logo">`.
- A line break or a control character in an address, a subject or a header is an error. It
  is never removed silently, because that is how strangers add recipients.
- `Mail.prepare` gives a `Mail.Ready`, which always has the same bytes and Message-ID.

## A connection

| `Smtp.Settings` | | Default |
|---|---|---|
| `host`, `port` | | 465 |
| `security` | `:tls`, `:starttls`, `:insecure`, `:insecure_with_password` | `:tls` |
| `sign_in` | `:none`, `{:password, user, password}`, `{:token, user, token}` | `:none` |
| `authority` | a PEM certificate, for a server that the system does not trust | `nil` |
| `when_refused` | `:send_to_the_others`, `:send_to_nobody` | `:send_to_the_others` |
| `hello` | the name of this program for the server | `"localhost"` |
| `connect_ms`, `answer_ms`, `data_ms`, `write_ms`, `accept_ms` | | 10 s, 5 min, 2 min, 3 min, 10 min |
| `answer_bytes`, `message_bytes` | | 64 KB, 25 MB |

- `:tls` and `:starttls` both verify the certificate for `host`. STARTTLS is usually at port 587.
- `:insecure` refuses to send a password. `:insecure_with_password` sends it in the clear, for a
  server on your own machine.
- A token is an OAuth 2.0 access token. Getting and renewing it is up to your program.
- Secrets are not shown when the settings are printed, and are removed from the answers of
  the server.
- The default limits are long, as RFC 5321 asks. With a short `accept_ms` an accepted message
  can look lost. So send from a process of its own, not while somebody waits for a page.

One `Smtp` is one connection, for one process at a time, and can deliver many messages.
Servers close an idle one after a few seconds.

## What happened

| `Smtp.deliver` gives | |
|---|---|
| `{:ok, receipt}` | the server accepted it for everybody |
| `{:partial, receipt, refused}` | accepted for `receipt.accepted`, and not for `refused` |
| `{:error, {:recipients, refused}}` | not accepted for anybody, and not sent |
| `{:error, {:unknown, message_id}}` | all was sent and no answer came: **it may have been delivered** |
| `{:error, why}` | not delivered to anybody |

The other reasons of `Smtp.Failure`:

| | |
|---|---|
| `{:temporary, step, answer}`, `{:permanent, step, answer}` | the server refused at that step; `answer` has `code`, `status` and `text` |
| `{:content, why}` | the message is wrong, or a file changed |
| `{:too_large, size, most}` | larger than the server or `message_bytes` allows |
| `{:unsupported, what}`, `{:setting, what}` | the server cannot do it, or a setting is wrong |
| `:password_in_the_clear` | a password with `security: :insecure` |
| `{:host, why}`, `{:network, step, why}`, `{:tls, step, why}`, `{:timeout, step}` | no connection, or it failed |
| `{:protocol, step, what}` | the server broke the rules of SMTP |
| `{:closed, step}`, `:closed` | the server closed, or this connection was closed already |

`Smtp.retry?(why)` says whether the message was certainly not delivered and may be sent
again later. `Smtp.show(why)` is a text for people, and may have addresses in it. Another
server may still refuse an accepted message later, and then a bounce goes to the sender.

## DKIM

```elixir
from std.io import { File }
from zymail import { Dkim, Mail }
from std.crypto import { SigningKey }

mod Signing do
  pub fn signed(ready: Mail.Ready) :: Result(Mail.Ready, String) do
    with {:ok, pem} <- key_file() do
      case SigningKey.read(pem) do
        {:error, why} ->
          {:error, "not a key that can sign: #{why}"}

        {:ok, key} ->
          case Dkim.signed(ready, %Dkim.Signer{domain: "example.com", selector: "mail2026", key: key}) do
            {:ok, done} -> {:ok, done}
            {:error, why} -> {:error, Dkim.show(why)}
          end
      end
    end
  end

  fn key_file() :: Result(Binary, String) do
    case File.read_binary("key.pem") do
      {:ok, pem} -> {:ok, pem}
      {:error, _} -> {:error, "key.pem cannot be read"}
    end
  end
end
```

`Dkim.signed` adds a signature to a message. It is for your own mail server, because most
providers sign by themselves.

- `SigningKey` is in `std.crypto` and reads RSA and Ed25519 keys in PEM. RSA needs 2048 bits,
  or 1024 with `least_bits: 1024`.
- `Dkim.record(SigningKey.public(key))` is the text for the TXT record at
  `SELECTOR._domainkey.DOMAIN`. For RSA a zone file needs it split into strings of 255 bytes.
- Not every receiver checks Ed25519 yet. To sign with both, call it twice with two selectors.
- `Dkim.OutsideSigner` is for a key that stays in a vault or an HSM.

## Testing your program

Let your code take a function that delivers, and give it another one in a test:

```elixir
from zymail import { Mail, Smtp }

mod Notices do
  pub fn sent(to: String, deliver: (Mail.Ready) -> Smtp.Delivery) :: Bool do
    let mail = %Mail{
      sender: %Mail.Address{email: "shop@example.com"},
      to: [%Mail.Address{email: to}],
      subject: "Ready",
      text: "Your order is ready."
    }

    case Mail.prepare(mail) do
      {:error, _} ->
        false

      {:ok, ready} ->
        case deliver(ready) do
          {:ok, _} -> true
          _ -> false
        end
    end
  end

  pub fn nobody_listens(to: String) :: Bool, do: sent(to, fn _ -> {:error, :closed} end)
end
```

With `date` and `message_id` given, `Mail.bytes(ready)` is always the same.
