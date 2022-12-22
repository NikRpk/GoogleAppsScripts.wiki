## s
Here are some of the basics of Javascript in the Google Apps Script environment that will be useful for nearly all functions. 
Each item here is to be seen as a small building block and not a whole function in of itself. 

### Starting a script
sadasdsa
``` javascript
function test() {
    var ss = SpreadsheetApp.getActive();
    var sheet = ss.getSheetByName("Sheet Name");
};
```