# Installation

## Installing the MailExtension

External Editor Revived is available from https://addons.thunderbird.net/en-GB/thunderbird/addon/external-editor-revived/.

Alternatively you can find the latest releases at [Releases](https://github.com/Frederick888/external-editor-revived/releases).

Download the `external-editor-revived-vX.Y.Z.xpi` file and in Thunderbird, navigate to Add-ons and Themes -> Extensions, click on the gear icon in the top-right corner, then choose Install Add-on From File.

## Installing the Native Messaging Host

First you'll still need a UNIX shell and a terminal for most things to work.

In this example, we'll use [Cygwin](https://www.cygwin.com/). Cygwin ships a copy of Bash and [Mintty](https://mintty.github.io/) by default.

After your Cygwin is all set, download `windows-latest-msvc-native-messaging-host-vX.Y.Z.zip` from [Releases](https://github.com/Frederick888/external-editor-revived/releases). Unzip it and in Mintty `chmod +x external-editor-revived`.

Execute the binary and you'll see something like:
```
Please create 'external_editor_revived.json' manifest file with the JSON below.
Consult https://wiki.mozilla.org/WebExtensions/Native_Messaging for its location.

{
  "name": "external_editor_revived",
  "description": "Edit emails in external editors such as Vim",
  "path": "/path/to/external-editor-revived",
  "type": "stdio",
  "allowed_extensions": [
    "external-editor-revived@tsundere.moe"
  ]
}
```

Save the JSON to somewhere you like, then open Registry Editor, navigate to `HKEY_CURRENT_USER\Software\Mozilla\NativeMessagingHosts`, create a key called `external_editor_revived`, and set its default value to the JSON file's full path in the end.

![image](https://user-images.githubusercontent.com/4507647/177987372-e68e7c1a-72f0-4148-9f0a-88cedda87ad3.png)

(I only have the access to a Japanese Windows box, where the Yen ￥ symbols you see are actually backslashes `\`. I can replace this screenshot if anyone's willing to contribute one from an English system.)

## Configuration

External Editor Revived must be configured first, since the default settings don't work out of the box under Windows.

In Thunderbird, navigate to Add-ons and Themes -> Extensions, click on the wrench button of External Editor Revived, select Custom from the Editor drop-down menu, and then fill in with the following settings:

- Shell: `C:\cygwin64\bin\bash.exe`
- Command template: `C:/cygwin64/bin/mintty.exe --hold never --window normal --exec C:/cygwin64/bin/vim.exe /path/to/temp.eml`

![image](https://user-images.githubusercontent.com/4507647/177987567-beb074e9-53e7-45d6-bc34-3527c266d493.png)

## PowerShell

It was reported that using PowerShell and a terminal emulator, e.g. [Alacritty](https://github.com/alacritty/alacritty), could also work. See: https://github.com/Frederick888/external-editor-revived/discussions/78.