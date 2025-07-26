# Environment Setup

## Step 1: Install ChromeDriver

Download the driver that matches your Chrome version from:
👉 https://sites.google.com/a/chromium.org/chromedriver/

Place the chromedriver.exe in a directory included in your system PATH.

## Step 2: .env Configuration

Make sure your .env file includes:

GOOGLE_FORM_lINK=your_google_form_link_here
ZILLOW_WEBSITE=the_zillow_url_here

## Step 3: Form Field Order

Your Google Form must have 3 input fields in this order:

* Address

* Price

* Link