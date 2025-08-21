# Automated Cookie Clicker Game Bot Using Selenium

This project is a Python bot that plays the [Cookie Clicker](https://ozh.github.io/cookieclicker/) game automatically using Selenium WebDriver.  
It clicks the big cookie and purchases upgrades to maximize your cookie count over time.

## Features

- Automatically clicks the big cookie.
- Buys the most expensive available upgrade every 5 seconds.
- Runs for 5 minutes by default.
- Handles language selection popup.

## Requirements

- Python 3.x
- [Selenium](https://pypi.org/project/selenium/)
- [ChromeDriver](https://sites.google.com/chromium.org/driver/) (must be installed and in your PATH)
- Google Chrome browser

## Installation

1. Clone this repository:
    ```bash
    git clone https://github.com/your-username/your-repo-name.git
    cd your-repo-name
    ```

2. Install dependencies:
    ```bash
    pip install selenium
    ```

3. Download and install [ChromeDriver](https://sites.google.com/chromium.org/driver/) compatible with your Chrome version.

## Usage

Run the bot with:
```bash
python main.py
```

The bot will open the Cookie Clicker game, select English, and start playing automatically.

## License

This project is licensed under the MIT License.