## nodemailer@10.6.1 → nodemailer@10.6.10

0 added, 0 removed, 1 changed — **breaking for the facade's users**.

- **changed** `Transport.send`
  - before: `(mail: MailMessage<SMTPSentMessageInfo>, callback: ResultCallback<SMTPSentMessageInfo>) => void`
  - after: `(mail: MailMessage<SMTPSentMessageInfo>, callback: TransportCallback<SMTPSentMessageInfo>) => void`
