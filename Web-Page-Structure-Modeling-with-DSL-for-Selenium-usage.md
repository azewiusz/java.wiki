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
        }

In braces we define view name for which we will be defining elements, name should consist of ( 'a'..'z' | 'A'..'Z' | '0'..'9' | '_' | '|')+, in general that should result in a valid Java class name.
In file there are permitted comments in /** A comment **/. Locators are typed similarly to class fields.
First goes id of field e.g. Login, then after separator : goes field type specifier (this will turn into class name). Permitted are following types of fields: 

    DDL - Drop Down Box
    LBL - Label
    TXT - Text field
    BTN - Button
    CHB - Checkbox
    RBN - unknown type

These types are abstract ones, they are used in final java generated code to help indicate type of target field to end user, they do not have effect on target type of WebDriver locator/field except that will be represented as distinct classes with identical structure.

After type declaration in another braces we have locator definition, first goes locator type, this is important as will result in appropriate selection of By locator strategy in target Java class.
Available locator types are:

    id
    cssSelector
    xpath
    className
    linkText
    name
    partialLinkText
    tagName

After locator type declaration goes =, then goes ''LOCATOR TEXT'', I chosed to use '' as it does not collide with xpath locators, we only need to remember to use double quotes in string literals in locator bodies.
Locators can contain special placeholders - $#parameter#$ , you can use as many as you want to define place in locator where custom parameter should be injected during execution, such named parameters will be turned into method parameters in Java.

Example placeholder in xpath locator:
```java
SchoolType:LBL(xpath=''//a[text()='$#schoolType#$' and contains(@href,'/confirmed')]'');
```
Above locator will turn into Java class as below:

```java
package com.scripter.nk.custom;
import com.po.pageobjects.*;
import java.util.HashMap;
import org.openqa.selenium.By;

public class SchoolType_LBL<T> {

    public T value;
    public By locator;
    public String locatorString;

    HashMap<String,String> valuesMap = new HashMap<String,String>();

    public SchoolType_LBL(String loc){ locatorString = loc;};

    public By getLocator( String schoolType)
    {
        valuesMap.clear();
        valuesMap.put("$#schoolType#$",schoolType);
        String tempLocator = STemplate.applyMapping(valuesMap,locatorString);
        locator = By.xpath(tempLocator);
        return locator;
    }       
}
```
Furthermore there will be generated a separate top class for entire view where our field will be just a class property of type as specified above:
```java
public class NK_HOME_PAGE {
/** SchoolType Locator Function: //a[text()='$#schoolType#$' and contains(@href,'/confirmed')] */
 public SchoolType_LBL<java.lang.String> SchoolType = new SchoolType_LBL<java.lang.String>("//a[text()='$#schoolType#$' and contains(@href,'/confirmed')]"); 
  public NK_HOME_PAGE(){};


/**
* Opens specified view using declared parameters
*/
 public void openView( WebDriver driver  )
{
}
}
```

Please take a note that above openView method is not used, it is just leftover from prototyping phase of language.
Now, how accessing of locator code would look like wiht WebDriver context? see below:
```java
 NK_HOME_PAGE nk = new NK_HOME_PAGE();              
 driver.findElement(nk.SchoolLocator.getLocator("ground school"));
                
```

Notice this is cleaner than using raw xpath with concatenation somewhere in the middle of the xpath. 