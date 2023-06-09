Welcome to the Google Apps Scripts wiki! This is the documentation with some basics and also some more advanced features/mini functions. 

Please review the sidebar on the right to see the different pages. 

If you need help, suggestions for improvements or want new features, please raise an issue here in [GitHub](https://github.com/NikRpk/GoogleAppsScripts/issues/new). 


***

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

For a more advanced use if you don't know how big your array will be beforehand, you can also use the `length` method as an input. To get the width (columns), you need to access the first element (row) of the array and this is done by the square brackets and a 0 (counting in an array is started at 0 and not 1).
 
``` javascript
function test() {
  var ss = SpreadsheetApp.getActive();
  var sheet = ss.getActiveSheet();
  var data = sheet.getRange("A2:B10").getValues();

  // advanced 
  sheet.getRange("A4:C4").setValues(data);

  var rows = data.length;
  var columns = data[0].length;

  sheet.getRange(4, 1, rows, columns)
};
```

### Advanced arrays 
We saw some examples of arrays above based on ranges but these are still basic and you can make your own (e.g. as an output of calculations) and these do not have to be the same size. Here you can use the `push` method to add something to the end of an array. 


``` javascript
function test() {
  var ss = SpreadsheetApp.getActive();
  var sheet = ss.getActiveSheet();
  var data = [];
  
  data.push(["A","B","C"])
  data.push(["D"])
  // Would output [[A, B, C], [D]]
};
```

## Useful mini functions & features
### Current date and time 
To get the current data and time, please use the `Utilities` class and and the `new Date()` function. You can then customise the format of date and time. Please google for more formatting options. 
``` javascript
function test() {
  timestamp = Utilities.formatDate(new Date(), Session.getScriptTimeZone(), "yyyy-MM-dd HH:mm:ss");
  // Would output 2022-12-22 12:26:32 at the time of writing
};
```

### Check box 
This will pop up a small box asking the user a question and has a yes and a no button. The user input can then be used to execute code depending on the answer. See more examples [here](https://github.com/NikRpk/GoogleAppsScripts/wiki/Sample-Scripts-and-Functions#alert-boxes--message-boxes). 
``` javascript
function test() {
  var ui = SpreadsheetApp.getUi();
  alert = ui.alert("Check", "Are you sure you want to create the event?", SpreadsheetApp.getUi().ButtonSet.YES_NO);
  if ( alert == ui.Button.YES) {
    Logger.log("The user clicked yes")
  }
  else {
    Logger.log("The user clicked no")
  }
};
```

### Clearing content, format, and validations
These will clear the selected ranges of all content and set them back the original. Useful for clearing user input fields for example. 

``` javascript
function test() {
  var ss = SpreadsheetApp.getActive();
  var sheet = ss.getActiveSheet();

  sheet.getRange("A2:B10").clearContent();
  sheet.getRange("A2:B10").clearFormat();
  sheet.getRange("A2:B10").clearDataValidations();
};
```

### Try and catch
TO ADD
``` javascript
function test() {
  var ss = SpreadsheetApp.getActive();
  var sheet = ss.getActiveSheet();
};
```

# Loops
Loops are very useful and versatile as they allow a program to repeat the same action again and again for a predetermined length. This can be for each item in an array, each row, while a condition is true, etc. 

### For loop
A `for` loop is a loop that does a certain action for each item specified. A common example would be for each cell in a range, to format the cell. Also often combined with if conditions. 

Imagine you have a long list of people with name, age, and location in a sheet. Then you want to highlight any row where the person is older than 50. 
1. You would first define the range that the function would look through. 
2. Then you start a `for` loop with three inputs: a counter that starts at 0, the maximum of the counter (otherwise the function will go on for ever), and how much the counter will increase by each time the loop runs. 
3. Then you can add an if condition that checks if the person is above 50. Here you already start using the counter as you want to check a certain row in your array (first square brackets) and then within that array, the second column (second set of square brackets). Remember that javascript starts counting at 0 and not 1 so the second column is 1 and not 2. 
4. If the condition is met, we want to set the background colour of the cell to a bright green so that we can easily see it. Note that here we are manipulating the actual sheet/cells again and not the range itself which has no attributes such as colours. 

``` javascript
function test() {
  var ss = SpreadsheetApp.getActive();
  var sheet = ss.getActiveSheet();
  var range = sheet.getRange("A1:C").getValues();
  
  for (var i = 0; i < range.length; i ++) {
    if (range[i][1] > 50) {
      sheet.getRange(i+1, 1, 1, 3).setBackground("#96dc14");
    };
  };
};
```

# Blocks
``` javascript
function test() {
  var ss = SpreadsheetApp.getActive();
  var sheet = ss.getActiveSheet();
};
```

# Checks
If you want to check if something is a date
``` javascript
function test() {
  data[i] instanceof Date
};

// Returns true or false
```
