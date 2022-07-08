# Installation and Configuration

- [Linux](./Linux)
- [macOS](./macOS)
- Windows

# Screenshots

# Tips and Troubleshooting

## Editing emails

External Editor Revived presents emails in a format similar to EML:
```
Header1: foo
Header2: bar

Body
```

***NB*** The blank line above body is mandatory.

You can add or remove headers yourself. External Editor Revived recognises the following headers:

- `From`
- `To`
- `Cc`
- `Bcc`
- `Reply-To`
- `X-ExtEditorR-Send-On-Save`

## Send on Save

If you use `X-ExtEditorR-Send-On-Save: true` header in your email, External Editor Revived will try sending it out immediately after the editor process exits.

## Plain text emails

For the best experience, configure Thunderbird to compose emails in plain text.

Navigate to Account Settings -> Composition & Addressing, then uncheck Compose messages in HTML format. You need to do this for all accounts that you'd like to use External Editor Revived with.

For more details, see: http://kb.mozillazine.org/Plain_text_e-mail_%28Thunderbird%29.

## Troubleshooting

### Where can I find logs?

Tools -> Developer Tools -> Error Console.

### I updated the MailExtension and the messaging host and it's now complaining 'version mismatch'

You need to reload the extension for it to pick up the latest messaging host binary.

Alternatively just restart Thunderbird.