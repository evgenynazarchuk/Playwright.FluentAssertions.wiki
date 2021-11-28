Welcome to the Playwright.FluentAssertions wiki!

# Installation

Create a test project and add the Playwright dependency.

Run commands:

`dotnet new nunit -n PlaywrightTests`

`cd PlaywrightTests`

`dotnet add package Microsoft.Playwright.NUnit --version 1.17.0`

`dotnet add package Playwright.Synchronous --version 1.17.0.4`

`dotnet add package Playwright.FluentAssertions --version 1.17.0.4`

`playwright install`

# First test project

Add code to UnitTest.cs
```csharp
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
        Page.Goto("https://playwright.dev/dotnet")

            .Should().HaveTitle("Fast and reliable end-to-end testing for modern web apps | Playwright .NET")
            .Should().HaveElementInnerText("header > div > h1", "Playwright enables reliable end-to-end testing for modern web apps.")

            .Should().HaveElementAttributeValue("body", "style", "overflow: visible")
            .Should().HaveElementComputedStyle("body", "color", "rgb(245, 246, 247)")
            .Should().HaveElementComputedStyle("body", "fontFamily", "system-ui, -apple-system, \"Segoe UI\", Roboto, Ubuntu, Cantarell, \"Noto Sans\", sans-serif, BlinkMacSystemFont, \"Segoe UI\", Helvetica, Arial, sans-serif, \"Apple Color Emoji\", \"Segoe UI Emoji\", \"Segoe UI Symbol\"")

            .Should().HaveCheckedElement("input[class='react-toggle-screenreader-only']");

        Page.Click("div[class='react-toggle-track']")
            .Should().HaveNotCheckedElement("input[class='react-toggle-screenreader-only']")
            .Should().HaveElementComputedStyle("body", "color", "rgb(28, 30, 33)");

        Page.QuerySelector("input[placeholder='Search']")!
            .Should().BeEditable();
    }
}
```

# Fluent assertions methods
## Methods for IPage
HaveTitle

HaveNotTitle

HaveContent

HaveNotContent

HaveCheckedElement

HaveNotCheckedElement

HaveDisabledElement

HaveNotDisabledElement

HaveEditableElement

HaveNotEditableElement

HaveEnabledElement

HaveNotEnabledElement

HaveHiddenElement

HaveNotHiddenElement

HaveVisibleElement

HaveNotVisibleElement

HaveElementTextContent

HaveNotElementTextContent

HaveElementInnerHTML

HaveNotElementInnerHTML

HaveElementInnerText

HaveNotElementInnerText

HaveElementInputValue

HaveNotElementInputValue

HaveElementAttribute

HaveNotElementAttribute

HaveElementAttributeValue

HaveElementComputedStyle

## Methods for IElementHandle
BeChecked

BeNotChecked

BeDisabled

BeDisabled

BeEditable

BeNotEditable

BeEnabled

BeNotEnabled

BeHidden

BeNotHidden

BeVisible

BeNotVisible

HaveTextContent

HaveNotTextContent

HaveInnerHTML

HaveNotInnerHTML

HaveInnerText

HaveNotInnerText

HaveInputValue

HaveNotInputValue

HaveAttribute

HaveNotAttribute

HaveAttributeValue

HaveComputedStyle

## Methods for IFrame
HaveTitle

HaveNotTitle

HaveContent

HaveNotContent

HaveCheckedElement

HaveNotCheckedElement

HaveDisabledElement

HaveNotDisabledElement

HaveEditableElement

HaveNotEditableElement

HaveEnabledElement

HaveNotEnabledElement

HaveHiddenElement

HaveNotHiddenElement

HaveVisibleElement

HaveNotVisibleElement

HaveElementTextContent

HaveNotElementTextContent

HaveElementInnerHTML

HaveNotElementInnerHTML

HaveElementInnerText

HaveNotElementInnerText

HaveElementInputValue

HaveNotElementInputValue

HaveElementAttribute

HaveNotElementAttribute

HaveElementAttributeValue

## Methods for ILocator
BeChecked

BeNotChecked

BeDisabled

BeNotDisabled

BeEditable

BeNotEditable

BeEnabled

BeNotEnabled

BeHidden

BeNotHidden

BeVisible

BeNotVisible

HaveTextContent

HaveNotTextContent

HaveInnerHTML

HaveNotInnerHTML

HaveInnerText

HaveNotInnerText

HaveInputValue

HaveNotInputValue

HaveAttribute

HaveNotAttribute

HaveAttributeValue


