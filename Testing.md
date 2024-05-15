# Selenium Webdriver

> Selenium is a browser automation library. Most often used for testing web-applications, Selenium may be used for any task that requires automating interaction with the browser.

<br>

## ⇨ Setup with npm

```npm
npm install selenium-webdriver
```

<br>

## ⇨ Additional Requirements

> You will need to download additional components to work with each of the major browsers. 
> The drivers for Chrome, Firefox, and Microsoft's IE and Edge web browsers are all standalone executables that should be placed on your system path.

Browser | Component
-- | --
Chrome | [chromedriver(.exe)](http://chromedriver.storage.googleapis.com/index.html)
Internet Explorer | [IEDriverServer.exe](https://www.selenium.dev/downloads/)
Edge | [MicrosoftWebDriver.msi](http://go.microsoft.com/fwlink/?LinkId=619687)
Firefox | [geckodriver(.exe)](https://github.com/mozilla/geckodriver/releases/)

<br>

## ⇨ Usage Example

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

