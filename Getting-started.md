Welcome to the Playwright.FluentAssertions wiki!

# Installation

Create a test project and add the Playwright dependency.

Run commands:

`dotnet new nunit -n PlaywrightTests`

`cd PlaywrightTests`

`dotnet add package Microsoft.Playwright.NUnit --version 1.17.0`

`dotnet add package Playwright.Synchronous --version 1.17.0.2`

`dotnet add package Playwright.FluentAssertions --version 1.17.0.1`

`playwright install`

# First test project

Add code to UnitTest.cs
```csharp
using NUnit.Framework;
using Microsoft.Playwright.NUnit;
using Playwright.Synchronous;
using Playwright.FluentAssertions;

using NUnit.Framework;
using Microsoft.Playwright.NUnit;
using Playwright.Synchronous;
using Playwright.FluentAssertions;

namespace PlaywrightNUnitDemo;

public class Tests : PageTest
{

    [Test]
    public void Test1()
    {
        Page.Goto("https://playwright.dev/dotnet");
        Page.Should().HaveTitle("Fast and reliable end-to-end testing for modern web apps | Playwright .NET")
            .Should().HaveElementInnerText("header > div > h1", "Playwright enables reliable end-to-end testing for modern web apps.");
    }
}