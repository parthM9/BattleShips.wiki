# Naming Convention

## Camel Case
The practice of writing where compound words or phrases are joined without space and the first letter character of all words is uppercase except the first word. 

E.g. "camelCase", "fireMissle", "perfectShot" 

Identifier Types:
* Local Variable
* Parameter

## Pascal Case
Similar to Camel Case, but the first character of each word begin with a capital letter.

E.g. "PascalCase", "FireMissle", "PerfectShot"

Identifier Type:
* Class
* Method

# Layout Convention

1. Use TAB for indentation. DO NOT use space
2. Comment should be in same level of indentation.

Good:
`
// Comment
String displayMessage = "Hello ";`

Not Good:

// Comment

     String displayMessage = "Hello "; 

3. Curly Brace should be in same level of indentation. 

if(...)

{

   //Comment

   .....

}

## Avoid
* Avoid using abbreviations when naming. Name such as ID, XML, HTTP and so forth are exceptional.

E.g. use "userGroup;" instead of "usrGroup". "StudentID" is exceptional.

* Avoid capitalise every character for constant and readonly variable.

E.g. use "public static const string ItemType;" instead of "ITEMTYPE".

* Avoid underscore in identifier. Private static variable are exceptional.

E.g. use "TimeLeft" instead of "Time_left". "private DateTime _registrationDate;" is exceptional. 
  
