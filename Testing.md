# Selenium Webdriver

> Selenium is a browser automation library. Most often used for testing web-applications, Selenium may be used for any task that requires automating interaction with the browser.

> Official Website: https://www.selenium.dev/documentation/webdriver/

> Instructions: https://www.npmjs.com/package/selenium-webdriver

<br>

## __1__ ⇨ Setup with npm

> Install the Selenium Webdriver via npm in the path:  
> _C:\Users\<user>\IdeaProjects\CookHub>_

```npm
npm install selenium-webdriver
```

<br>

## __2__ ⇨ Additional Requirements: __2.1__ | __2.2__ 

> You will need to download additional components to work with each of the major browsers. 
> The drivers for Chrome, Firefox, and Microsoft's IE and Edge web browsers are all standalone executables that should be placed on your system path.

<br>

### __2.1__ ⇨ Installation with WebDriver Manager (_recommended_)

> The WebDriver-Manager is an open source tool which automatically downloads the newest version of WebDriver for the required browser.
> To install go to the path:
> _C:\Users\<user>\IdeaProjects\CookHub>_

```npm
npm install --save-dev webdriver-manager
```

<br>

> Install newest chrome WebDriver:
```npm
npx webdriver-manager update --chrome=true
```

> Install newest firefox WebDriver:
```npm
npx webdriver-manager update --gecko=true
```

<br>
<br>

### __2.2__ ⇨ Installation manually

Browser | Component
-- | --
Chrome | [chromedriver(.exe)](http://chromedriver.storage.googleapis.com/index.html)
Internet Explorer | [IEDriverServer.exe](https://www.selenium.dev/downloads/)
Edge | [MicrosoftWebDriver.msi](http://go.microsoft.com/fwlink/?LinkId=619687)
Firefox | [geckodriver(.exe)](https://github.com/mozilla/geckodriver/releases/)

<br>

## __3__ ⇨ Usage

### __3.1__ ⇨ Example

```ts
const { Builder, Browser, By, Key, until } = require('selenium-webdriver')

;(async function example() {
  let driver = await new Builder().forBrowser(Browser.FIREFOX).build()
  try {
    await driver.get('https://www.google.com/ncr')
    await driver.findElement(By.name('q')).sendKeys('webdriver', Key.RETURN)
    await driver.wait(until.titleIs('webdriver - Google Search'), 1000)
  } finally {
    await driver.quit()
  }
})()
```

<br>

### __3.2__ ⇨ Using the Builder API

> The Builder class is your one-stop shop for configuring new WebDriver instances. 
> Rather than clutter your code with branches for the various browsers, the builder lets you set all options in one flow. When you call `Builder#build()`, all options irrelevant to the selected browser are dropped:

```ts
const webdriver = require('selenium-webdriver')
const chrome = require('selenium-webdriver/chrome')
const firefox = require('selenium-webdriver/firefox')

let driver = new webdriver.Builder()
  .forBrowser(webdriver.Browser.FIREFOX)
  .setChromeOptions(/* ... */)
  .setFirefoxOptions(/* ... */)
  .build()
```


