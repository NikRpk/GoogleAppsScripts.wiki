## Overview
Here are some of the basics of Javascript in the Google Apps Script environment that will be useful for nearly all functions. 
Each item here is to be seen as a small building block and not a whole function in of itself. There are many more functions and often variations of the tools listed below so please also read the official documentation [here](https://developers.google.com/apps-script/reference). 
Please also familiarise yourself with the basics of Javascript such:
1. [Functions](https://www.w3schools.com/js/js_functions.asp)
2. [Variables](https://www.w3schools.com/js/js_variables.asp)
3. [Data types](https://www.w3schools.com/js/js_datatypes.asp)
4. [Lists and arrays](https://www.w3schools.com/js/js_arrays.asp)
5. [If statements](https://www.w3schools.com/js/js_if_else.asp)
6. [Loops](https://www.w3schools.com/js/js_loop_for.asp)
7. [Methods](https://www.w3schools.com/js/js_object_methods.asp)
8. [Logging](https://medium.com/google-developer-experts/how-to-get-the-most-out-of-the-new-google-apps-script-debugger-logging-8996b6a06cc6)
9. Much more :)

### General Hints
1. Difference between variable and just writing a command directly. 

## The basic building blocks
### Starting a script
This is the basis of most functions that will interact with a spreadsheet. This tells the function that you want to work in the active spreadsheet and then which sheet you want to work in. Other options also include opening by ID or URL. 
``` javascript
function test() {
  var ss = SpreadsheetApp.getActive();
  var sheet = ss.getSheetByName("Sheet Name");
};
```

### Selecting a range
The basic step is selecting a range (similar to when you select a cell or multiple cells (a range)). This tells the function where you want to do something such as setting the value, copying something, etc. There are two methods of selecting a range; either by telling it the exact address such as `A2:A5` or by specifying the starting row & column and then length of the range (# of rows) and the width (# of columns). The examples below are identical. 
``` javascript
function test() {
  var ss = SpreadsheetApp.getActive();
  var sheet = ss.getSheetByName("Sheet Name");
  var range1 = sheet.getRange("A2:B10");
  var range2 = sheet.getRange(2, 1, 9, 2); // format is (starting_row, starting_column, number_of_rows, number_of_columns)
};
```
Something to note here though is how Javascript reads this. It will read this as an array of arrays. Imagine an array is a single row at Javascript sees each cell as one value. So one row with details of a person in 3 columns would be `["Nkosi", "Cape Town", "23 years old"]`. This would be a one dimensional array (only dimension would be horizontal). Each item is separated by a comma. 

You can also have a two dimensional array (or array of arrays) which would be the most common if you are working with a spreadsheet. Here once again each row would be one array but multiple rows would be grouped together. Using the same example as above but with three people, it would be `[["Nkosi", "Cape Town", "23 years old"], ["Juan", "Santiago", "54 years old"], ["Zhao", "Taiwan, "91 years old"]]`. 

This becomes important when you want to manipulate arrays, add data to the sheet, or in loops. 

### Copy range
To copy/get the values of a range, you need to select the range and then use the `getValues` method. This takes the values of the selected range as you could imagine. Important here is the differentiation between `getValues` and `getValue`. The first will put out an array (even if you only selected a single cell) and the second will output only a single text field and only the first cell. 
``` javascript
function test() {
  var ss = SpreadsheetApp.getActive();
  var sheet = ss.getActiveSheet();

  var range = sheet.getRange("A2:B10").getValues();
};
```
### Paste/set range
To set the values of a range or cell, you can use the `setValue` or `setValues` command on a selected range (read above for the difference between Value and Values). You can use both cell references ("A2") or a cell address (2,1). Then set you values inside the brackets. This can be a custom array, something you copied from another range or a static value. 
``` javascript
function test() {
  var ss = SpreadsheetApp.getActive();
  var sheet = ss.getActiveSheet();
  var data = sheet.getRange("A2:B10").getValues();

  sheet.getRange("A4:C4").setValues(data);
};
```

## Useful mini functions
### Current date and time 
To get the current data and time, please use the `Utilities` class and and the `new Date()` function. You can then customise the format of date and time. Please google for more formatting options. 
``` javascript
function test() {
  timestamp = Utilities.formatDate(new Date(), Session.getScriptTimeZone(), "yyyy-MM-dd HH:mm:ss");
  // Would output 2022-12-22 12:26:32 at the time of writing
};
```


``` javascript
function test() {
  var ss = SpreadsheetApp.getActive();
  var sheet = ss.getActiveSheet();
};
```
``` javascript
function test() {
  var ss = SpreadsheetApp.getActive();
  var sheet = ss.getActiveSheet();
};
```
``` javascript
function test() {
  var ss = SpreadsheetApp.getActive();
  var sheet = ss.getActiveSheet();
};
```