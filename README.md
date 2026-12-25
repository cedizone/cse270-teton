# Teton Chamber Website

**A website that tests itself**

## What it is

A chamber of commerce website with a set of automated tests and a pipeline that runs them. It was my project for CSE 270, a software testing class.

## The problem it solves

A small change can break a page that nobody is looking at. Checking every page by hand after each change is slow, and people forget. Automated tests do it every time.

## How it works

1. Selenium opens a hidden Chrome browser and uses the site like a visitor. It checks the title, the spotlights, the directory and the sign-up form.
2. Other tests check how the code handles answers from the data and user services, using stand-in replies.
3. GitHub Actions runs everything on each push to the main branch.
4. The pipeline checks the style with flake8, runs the tests, scans the code for security problems with CodeQL, and publishes only if all of that passes.

## What you need

- **Languages:** Python 3.12 for the tests, and HTML, CSS and JavaScript for the site
- **Libraries:** pytest, selenium, requests, pytest-mock and flake8
- **Browser:** Google Chrome
- **Data service:** Django
- **Automation:** a GitHub account with Actions

## Build it yourself

1. Clone the repository.
2. Run `pip install pytest selenium requests pytest-mock requests-mock flake8`.
3. In the main folder, start the site with `python -m http.server 5500`.
4. In a second terminal, run `pytest`.
5. Break something on purpose, such as the page title, and watch the test catch it.
6. Open `.github/workflows/main.yml` to see how the pipeline is put together.

## What I learned

A test is only useful if it can fail. Break the thing it protects, and make sure the test notices.

---

More of my work: [ebenezermensah.com](https://ebenezermensah.com/projects/)
