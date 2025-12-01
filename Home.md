Used by millions of websites, [Akismet](https://akismet.com) filters out hundreds of millions of spam comments from the Web every day.
Add Akismet to your [.NET](https://dotnet.microsoft.com) applications and/or [PowerShell](https://learn.microsoft.com/en-us/powershell) scripts so you don't have to worry about spam again.

> [!WARNING]
> The Akismet service requires an API key.
> If you are not already registered, [sign up for an Akismet account](https://akismet.com/developers).

## Quick start
Install the latest version of **Akismet for .NET** with your package manager:

```shell
# .NET with NuGet
dotnet add package Belin.Akismet

# PowerShell with PSResourceGet
Install-PSResource Akismet
```

For detailed instructions, see the [installation guide](Installation).

## Usage
There are three different types of calls to [Akismet](https://akismet.com):

1. [Key verification](Key-verification) will verify whether a valid API key is being used. This is especially useful if you will have multiple users with their own Akismet subscriptions using your application.
2. [Comment check](Comment-check) is used to ask Akismet whether a given post, comment, profile, etc. is spam.
3. [Submit spam](Submit-spam) and [submit ham](Submit-ham) are follow-ups to let Akismet know when it got something wrong (missed spam and false positives). These are very important, and you shouldn't develop using the Akismet API without a facility to include reporting missed spam and false positives.

Before integrating this library into your application, you should [test your API calls](Testing) to ensure a proper usage.