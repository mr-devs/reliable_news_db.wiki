## Working notes

### newsdata.io

Should be straightforward. Just not sure that the coverage is comprehensive... 🧐

### serp

#### Certain types of articles to ignore
**Forbes**
- Anything by Kris Holt (i.e., URLs that contain "krisholt"). He writes about Forbes word games, etc.

**The Economist**
- URLs that contain `weeklyediton` — this is a summary page of many articles not a single article.

#### Cookies
- Certain sites, e.g., reuters.com, trigger a captcha test if you do not include cookies.
- See the `cookies.py` module of the package to see how you can manually collect cookies for given websites.
    - Using the cookies method seems to require using the `requests` package separately
        - This means that you download the URL content with `requests` and then set the HTML context explicitly with newspaper3k, then parse that (see below for problems).
        - **There may be a way to add this to the Article request but this needs to be figured out**
    - It is unclear if doing this for all sites is a good idea or not for a couple of reasons.
        - Using the generic `requests` approach seems to trigger problems for websites like nytimes.com which will no longer return any article text and instead returns "Please enable JS and disable any ad blocker."
        - There is a chance that providing a cookie for sites that have some sort of limited number of articles that you can view in a month will lead to other issues once that limit is hit. Presumably, without the cookie, this is less likely to happen.
