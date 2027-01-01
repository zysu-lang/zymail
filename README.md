# Zymail

Zymail is an experimental library for [zysu](https://github.com/zysu-lang/zysu) that writes
e-mail and delivers it by SMTP. `Mail` makes the message and never uses the network. `Smtp`
hands it to a mail server, and never sends anything twice by itself.

It is a personal project, made for fun and entirely vibecoded: AI models wrote the code,
and one person directed the work.

> **Zymail is not ready for production.** Names change between versions, and it has not had a
> security audit.

```elixir
from std.os import { Process }
from zymail import { Mail, Smtp }

mod Main do
  pub fn main(args: [String]) :: :ok do
    let mail = %Mail{
      sender: %Mail.Address{email: "shop@example.com", name: "The shop"},
      to: [%Mail.Address{email: "ana@example.com", name: "Ana"}],
      subject: "Your order is on its way",
      text: "Hello, Ana.",
      html: "<p>Hello, <b>Ana</b>.</p>"
    }

    case Mail.prepare(mail) do
      {:error, why} -> print("a bad message: #{Mail.show(why)}")
      {:ok, ready} -> told(sent(ready))
    end
  end

  fn sent(ready: Mail.Ready) :: Smtp.Delivery do
    let settings = %Smtp.Settings{
      host: setting("SMTP_HOST"),
      sign_in: {:password, setting("SMTP_USER"), setting("SMTP_PASSWORD")}
    }

    case Smtp.connect(settings) do
      {:error, why} -> {:error, why}

      {:ok, opened} ->
        var smtp = opened
        let done = Smtp.deliver(&smtp, ready)

        Smtp.close(smtp)
        done
    end
  end

  fn told(done: Smtp.Delivery) :: :ok do
    case done do
      {:ok, receipt} -> print("accepted for #{receipt.accepted}")
      {:partial, receipt, refused} -> print("accepted for #{receipt.accepted}, not for #{List.length(refused)}")
      {:error, {:unknown, id}} -> print("#{id} may have been delivered: check before you send it again")
      {:error, why} -> print("not sent: #{Smtp.show(why)}")
    end
  end

  fn setting(name: String) :: String do
    case Process.env(name) do
      nil -> ""
      value -> value
    end
  end
end
```

## Install

You need zysu 0.5.5 or later. In the folder of your project:

    zysu add zymail

[`examples/order`](examples/order) has an attachment and every setting, and
[`examples/signed`](examples/signed) a DKIM signature.

## What it is not

- **A production tool.** Expect breaking changes and undiscovered bugs.
- **Audited software.** Do not trust it with mail that matters.
- **A mail server.** It needs a server that relays mail. It does not deliver straight to the
  server of each recipient (MX), keep a queue, retry, or read mail.
- **Complete.** It has no S/MIME, PGP, templates, delivery reports, pipelining or
  connection pool.
- **A supported product.** There is no roadmap, and no commitment to support or continue it.

[`GUIDE.md`](GUIDE.md) has every field and setting, what each result means, DKIM and testing.

The tests of Zymail are kept apart and are not here. They use a mail server made for them;
Zymail has not been tried systematically with real providers.

## License

Apache 2.0, in [LICENSE](LICENSE).
