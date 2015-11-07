# Summary

This project has been initiated to provide new ways of expressing web page elements identification for use in e.g. unit tests with Selenium WebDriver. This is just another attempt to look closer on locator strategies, to see how elements can be expressed in source code of unit tests, especially where a complex xpath/css locators are involved.

# The Challenge

For those readers who are up-to date with current technologies on locator strategies and in general ways of accessing web page elements I can only remind some of existing solutions that in my work were not sophisticated enough to use them in production applications/tests.IN my work most challenging so far was encapsulation of quite complex locators into simply looking accessors, preferably parametrized. There is already solution called PageObjects from Google, which allows software enginers to express Web Page structure for use with Unit Tests and not only (page scrapping too). However when I looked closer at it I discovered some deficiencies in possible strategies that user can apply, especially in case of complex locators and heavily anynchronous ajax pages.