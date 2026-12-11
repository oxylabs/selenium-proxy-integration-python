# Oxylabs’ Residential Proxies integration with Selenium in Python

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-python&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-python&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-python&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-python&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

[<img src="https://img.shields.io/static/v1?label=&message=Python&color=brightgreen" />](https://github.com/topics/python) [<img src="https://img.shields.io/static/v1?label=&message=Selenium&color=orange" />](https://github.com/topics/selenium) [<img src="https://img.shields.io/static/v1?label=&message=Web-Scraping&color=yellow" />](https://github.com/topics/web-scraping) [<img src="https://img.shields.io/static/v1?label=&message=Rotating%20Proxies&color=blueviolet" />](https://github.com/topics/rotating-proxies)

- [What is Selenium proxy integration in Python?](#what-is-selenium-proxy-integration-in-python)
- [Requirements](#requirements)
- [Proxy Authentication](#proxy-authentication)
- [Testing Proxy Connection](#testing-proxy-connection)
- [Full Code](#full-code)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is Selenium proxy integration in Python?

Selenium drives a real browser, so routing it through a proxy means configuring the browser, not
an HTTP client. That is straightforward until authentication enters the picture: Selenium's own
proxy settings have no place to put a username and password, and the browser answers a proxy
authentication challenge with a native dialog that WebDriver cannot dismiss.

The usual answer, and the one in this repository, is to hand the credentials to the browser
another way — here with Selenium Wire, which extends Selenium's Python bindings to carry
authenticated proxy settings. The code below sets that up and then verifies it, which is the step
worth keeping: a misconfigured proxy fails silently by simply using your own IP.

## Requirements

For the integration to work, you'll need to install
[Selenium Wire](https://github.com/wkeeling/selenium-wire) 
to extend Selenium’s Python bindings as implementing proxies
that require authentication using default Selenium module 
complicates the process too much.

You can do it using `pip` command:
```bash
pip install selenium-wire
```

Another recommended package is `webdriver-manager`. It simplifies the management
of binary drivers for different browsers, so you don't need to manually download
a new version of a web driver after each update. Visit the 
[official project directory](https://pypi.org/project/webdriver-manager/) on pypi to
find out more information. 

You can install the following using `pip` as well:
```bash
pip install webdriver-manager
```

Required version of Python: `Python 3.5` (or higher)

## Proxy Authentication

For proxies to work, you'll need to specify your account credentials inside 
the [main.py](https://github.com/oxylabs/selenium-proxy-integration/blob/main/main.py) file.

```python
USERNAME = "your_username"
PASSWORD = "your_password"
ENDPOINT = "pr.oxylabs.io:7777"
```

Adjust the `your_username` and `your_password` value fields with the username and password of 
your Oxylabs account.

## Testing Proxy Connection

To see if the proxy is working, try visiting [ip.oxylabs.io/location](https://ip.oxylabs.io/location) 
If everything is working correctly, it will return an IP address of a proxy that you're using.

## Full Code
```python
from selenium.webdriver.common.by import By
from seleniumwire import webdriver
# A package to have a chromedriver always up-to-date.
from webdriver_manager.chrome import ChromeDriverManager

USERNAME = "your_username"
PASSWORD = "your_password"
ENDPOINT = "pr.oxylabs.io:7777"


def get_chrome_proxy(user: str, password: str, endpoint: str) -> dict:
    wire_options = {
        "proxy": {
            "http": f"http://{user}:{password}@{endpoint}",
            "https": f"http://{user}:{password}@{endpoint}",
        }
    }

    return wire_options


def execute_driver():
    options = webdriver.ChromeOptions()
    options.headless = True
    seleniumwire_options = {
        **get_chrome_proxy(USERNAME, PASSWORD, ENDPOINT),
        "driver_path": ChromeDriverManager().install(),
    }
    driver = webdriver.Chrome(
        options=options,
        seleniumwire_options=seleniumwire_options,
    )
    try:
        driver.get("https://ip.oxylabs.io/location")
        return f'\nYour IP is: {driver.find_element(By.CSS_SELECTOR, "pre").text}'
    finally:
        driver.quit()


if __name__ == "__main__":
    print(execute_driver())
```

If you're having any trouble integrating proxies with Selenium and this guide didn't help 
you - feel free to contact Oxylabs customer support at support@oxylabs.io.

## Practical use cases

| Use case | What the setup gives you |
| --- | --- |
| Scraping JavaScript-heavy sites | A real browser where rendering is required, with requests routed through a proxy |
| Geo-specific testing | A site loaded as a visitor in another country, to check localised pricing or content |
| Session-based collection | A browser session held on a consistent exit IP, for flows that span several pages |
| Automated QA | A site exercised from multiple regions as part of a test suite |
| Ad and content verification | What a page actually renders in a given market, rather than what it should render |
| Authenticated flows | A logged-in session kept stable while the traffic still leaves from the chosen location |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-python&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Why doesn't Selenium support authenticated proxies directly?

Selenium can set a proxy address, but its API has nowhere to put credentials. The browser then raises a native authentication dialog, which sits outside the page and so outside WebDriver's reach. Selenium Wire works around this by handling the proxy connection itself.

### Can I whitelist my IP instead of using a username and password?

Yes, and it is simpler where your IP is static. Whitelisting the machine's address in the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-python&groupid=877) removes the credential problem from the browser entirely.

### How do I confirm the proxy is actually being used?

Request a page that echoes the calling IP and compare it with your own, which is what the test step below does. Without this check a failed proxy configuration looks exactly like a working one.

### Does this work with headless browsers?

Yes. The same configuration applies in headless mode, which is the usual choice on a server.

### Which proxy type should I use?

It depends on the target. [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-python&groupid=877) suit sites that expect ordinary consumer traffic, while [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-python&groupid=877) are faster and cheaper where that is acceptable.

## Learn more

- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-python&groupid=877) — the proxy type used in this example
- [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-python&groupid=877) — a faster, lower-cost alternative
- [Proxy documentation](https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-python&groupid=877) — endpoints, authentication and targeting parameters
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-python&groupid=877) — credentials, IP whitelisting and usage

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=selenium-proxy-integration-python&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
