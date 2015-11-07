# Summary

This project has been initiated to provide new ways of expressing web page elements identification for use in e.g. unit tests with Selenium WebDriver. This is just another attempt to look closer on locator strategies, to see how elements can be expressed in source code of unit tests, especially where a complex xpath/css locators are involved.

# The Challenge

For those readers who are up-to date with current technologies on locator strategies and in general ways of accessing web page elements I can only remind some of existing solutions that in my work were not sophisticated enough to use them in production applications/tests.In my work most challenging so far was encapsulation of quite complex locators into simply looking accessors, preferably parametrized. There is already solution called PageObjects from Google, which allows software enginers to express Web Page structure for use with Unit Tests and not only (page scrapping too). However when I looked closer at it I discovered some deficiencies in possible strategies that user can apply, especially in case of complex locators and heavily anynchronous ajax pages.

The problem was time when exactly elements can be accessed on page, and no - lazy evaluation was not enough in real life scenarios that I saw on my own during work on various projects.

# The Idea

I started thinking of Object Model, expressed in an specific way, dedicated to exact domain of problem.
I named the elements and built prototype language for expressing Web Page View. It is basically very limited but yet useful model for storing Web Page Structure in dedicated file. File consists of a group of Views, each View is a grouping of elements which can have up to one individual location strategy. Location strategies are parametrized (optionally) to express complex accessors for e.g. tables or multi-dimensional structures in HTML/CSS. I had to constitute a language syntax which will be not colliding with syntax of languages that are used to express locators in Selenium WebDriver. Language prototype was done using ANTL4 compiler compiler and later built into maven mojo, so whoever decides to use it will need only define dependency and fire up plugin on dedicated file where Web Page Model is defined. To be clear language is compiled into Java classes whihc hold locators as parametrized methods. This way we avoid using direct xpath/css locators in Java/unit test code, instead of this we get a clear named variables which will point to Web Page Elements and will be accessible from within Classes, one class per defined View in our Domain Specific Language for expressing Web Page Structure.

# Language Syntax, by example

Below is an example of a model file which represents one view on a Facebook like portal of nk.pl. This has been prepared to show by example some complex structures that can be expressed using the language.

(NK_HOME_PAGE){
/**
	Definition of Home Page elements (maximal set)
**/
Login:TXT(id=''login_login'');
Password:TXT(id=''login_pass'');
LoginButton:BTN(cssSelector=''button.login_button'');
Spolecznosci:LBL(xpath=''//*[@id='page_menu_spolecznosci']/a'');
Szkoly:LBL(xpath=''//a[text()='Szkoły']'');

MiastoInput:TXT(id=''form2_city'');
FindMiastoBTN:BTN(cssSelector=''html.nktalk body div#body_id div#page div#page_content.clearfix div#content_main div#country div.grid_box.dark_box div.content div#quick_search div.inline_form form#form2 button.simple_button.simple_button_small'');
Cities:LBL(xpath=''//table[@class='cities list']/tbody/tr[$#city_no_plus1#$]/td[$#city_property_no_up_to_3#$]/a'');
SchoolType:LBL(xpath=''//a[text()='$#schoolType#$' and contains(@href,'/confirmed')]'');
SchoolListCount:LBL(xpath=''//ul[@class='schools list']//li'');
SchoolName:LBL(xpath=''//ul[@class='schools list']/li[$#index#$]//div[@class='school_name']/a'');
SchoolHref:LBL(xpath=''//ul[@class='schools list']/li[$#index#$]//div[@class='school_name']/a'');
        }
