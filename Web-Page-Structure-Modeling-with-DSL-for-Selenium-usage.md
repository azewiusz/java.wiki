# Summary

This document is dedicated to Testers and Engineers who cope with complex xpath/cssSelectors at work. I will present a way to turn raw xpath/cssSelector expressions into parametrised methods in Java using a custom made expression language compiled into Java classes. If you are interested in WebDriver, XPath/Css selectors you are welcome to read this article.

# The Challenge

Imagine yourself a locator that is really complex, such an example would be an xpath for accessing HTML table cell where knowing Column label.
```xpath
//table[@role='grid']/tbody/tr[1]/td[count(//table[@role='grid']/thead/tr/th[span/text()='Year']/preceding-sibling::*)+1]
```
Lets parametrize this xpath a little bit, we want to use ``row`` parameter and ``columnName`` parameter instead of label ``Year``, to do this we replace contents in appropriate places in xpath with special markup for parameter - ``$#row#$`` and ``$#columnName#$``.

```xpath
//table[@role='grid']/tbody/tr[$#row#$]/td[count(//table[@role='grid']/thead/tr/th[span/text()='$#columnName#$']/preceding-sibling::*)+1]
```

Lets put this xpath locator into a class by defining structure as below:

```
(VIEW_PAGE){
/**
 Here goes definition of a complex xpath that we want to parametrize
**/
TableCell:TXT(xpath=''//table[@role='grid']/tbody/tr[$#tableRow#$]/td[count(//table[@role='grid']/thead/tr/th[span/text()='$#tableColumnHeader#$']/preceding-sibling::*)+1]'');

}
```
After compilation to Java class the above fragment will make our xpath accessigle from within WebDriver code:

```java
String tableRow = "1",tableColumnHeader = "Year";
VIEW_PAGE vp = new VIEW_PAGE();
WebElement element = driver.findElement(vp.TableCell.getLocator(tableRow , tableColumnHeader ));            
```


For those readers who are up-to date with current technologies on locator strategies and in general ways of accessing web page elements I can only remind some of existing solutions that in my work were not sophisticated enough to use them in production applications/tests.In my work most challenging so far was encapsulation of quite complex locators into simply looking accessors, preferably parametrized. There is already solution called PageObjects from Google [a great reading here](http://martinfowler.com/bliki/PageObject.html), which allows software engineers to express Web Page structure for use with Unit Tests and not only (page scrapping too). However when I looked closer at it I discovered some deficiencies in possible strategies that user can apply, especially in case of complex locators and heavily anynchronous ajax pages.

The problem was time when exactly elements can be accessed on page, and no - lazy evaluation was not enough in real life scenarios that I saw on my own during work on various projects.

To fill in the gap that I think exists there I decided to make a small contribution in form of another DSL for solving some of problems that are not solvable using only page objects pattern.

# The Idea

I started thinking of Object Model, expressed in an specific way, dedicated to exact domain of problem.
I named the elements and built prototype language for expressing Web Page View. It is basically very limited but yet useful model for storing Web Page Structure in dedicated file. File consists of a group of Views, each View is a grouping of elements which can have up to one individual location strategy. Location strategies are parametrized (optionally) to express complex accessors for e.g. tables or multi-dimensional structures in HTML/CSS. I had to constitute a language syntax which will be not colliding with syntax of languages that are used to express locators in Selenium WebDriver. Language prototype was done using ANTLR4 compiler compiler and later built into maven mojo, so whoever decides to use it will need only define dependency and fire up plugin on dedicated file where Web Page Model is defined. To be clear language is compiled into Java classes which hold locators as parametrized methods. This way we avoid using direct xpath/css locators in Java/unit test code, instead of this we get a clear named variables which will point to Web Page Elements and will be accessible from within Classes, one class per defined View in our Domain Specific Language for expressing Web Page Structure.

# Language Syntax, by example

Below is an example of a model file which represents one view on a Facebook like portal of nk.pl. This has been prepared to show by example some complex structures that can be expressed using the language.
```
(NK_HOME_PAGE){
   /**
	Definition of Home Page elements (maximal set)
   **/
      Login:TXT(id=''login_login'');
      Password:TXT(id=''login_pass'');
      LoginButton:BTN(cssSelector=''button.login_button'');
      Spolecznosci:LBL(xpath=''//*[@id='page_menu_spolecznosci']/a'');
   }
```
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

After locator type declaration goes =, then goes ''LOCATOR TEXT'', I chose to use '' as it does not collide with xpath locators, we only need to remember to use prefferably double quotes in string literals in locator bodies.
Locators can contain special placeholders - $#parameter#$ , you can use as many as you want to define place in locator where custom parameter should be injected during execution, such named parameters will be turned into java.lang.String method parameters in Java.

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

}
```

Please take a note that above openView method is not used, it is just leftover from prototyping phase of language.
Now, how accessing of locator code would look like with WebDriver context? see below:
```java
 NK_HOME_PAGE nk = new NK_HOME_PAGE();              
 driver.findElement(nk.SchoolType.getLocator("ground school"));
                
```

Notice this is cleaner than using raw xpath with concatenation somewhere in the middle of the xpath.
Additionally when using nk.* auto-completion features of modern IDE will suggest locators enriched with description that comes from JavaDoc added to each locator to express target expression literal like cssSelector or tagName.

Basic inheritance from view to view is possible, we only need to define View that is source of inheritance first in the language model file then use below syntax to force inheritance of fields (this is pushing fields from source view to destination view making clones):

```
(RETAILER_FEEDBACK_PAGE_NVS) inherits (HOME_PAGE) {
(...)
}
```

We can also define enums inside locator, these enums will serve as distinct value holders for set of values.
They are not determinig final type of locator field but are rather helper types that will inherit type name from locator name/id suffixed with Enum keyword. SO for instance below definition of enum:

```
(RETAILER_FEEDBACK_PAGE_NVS) inherits (HOME_PAGE) {
      ContactLead:DDL(id=''ctl00_ContentPlaceHolder_ctl00_CCODE_DDL_RFB_CONTACT_PROSPECT'', enum=(,Y,N) );
}
```
Will turn into ``RETAILER_FEEDBACK_PAGE_NVS`` class with field ``ContactLead_DDL`` and additionally there will be created public Enum as below:

```java
package com.test.enums;

 public enum ContactLeadEnum  {
        Y("Y"),N("N");


        public String code;    

        private ContactLeadEnum(String value) {
            this.code = code;
        }

        public Object getValue() {
            return code;
        }

        public void setValue(Object val) {
            this.code = (String) val;
        }

    }
```
This will be a helper class that holds DDL option values as convenient enumeration that can be used from within Java language.

As you could see properties of proposed language make possible separation of locators from source code.
This could be considered as an advantage over plain xpath/cssLocator in code. This way locators as of now can be maintained by external team member responsible mainly for locator strategies for existing application views.We are making step towards true PageObject where less locators is used directly in code.


# Project Setup

In order to use mentioned prototype language to define page, and apply generated Classes to real life code we need to set up basic Maven project with reference to plugin hosted in this java repository - a Maven Mojo that generates sources for specified language file. You need to check out project and compile it locally with e.g. NetBeans so it will become available in your local maven repository.

## Configuration of plugin

The Maven plugin is configured through the pom.xml file, an example configuration section is below:

```xml
<build>
        <plugins>
            <plugin>
                <groupId>com.pageobjects2</groupId>
                <artifactId>pageobjects2-mojo</artifactId>
                <version>1.0</version>
                <configuration>
                    <files>
                        <property>
                            <name>nk_test.txt</name>
                            <value>com.scripter.nk</value>
                        </property>
                    </files>                   
                </configuration>
                <executions>
                    <execution>
                        <id>pageobjects2</id>
                        <goals>
                            <goal>pageobjects2</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
```
You can define as many language files as you want, but these need to be separated into distinct packages, therefore for defining such many language files for compilation there is a properties list where key value becomes file name and value is package name, default output directory for generated sources will be ``${basedir}/target/generated-sources/viewmodels``. The default source directory for model files is ``${basedir}/src/main/viewmodels``. These default parameters of plugin can be changed at configuration level by providing new configuration in ``outputDir`` element and in ``sourceDir`` element. It is possible also to define default package in ``defaultPackage`` configuration element.
 