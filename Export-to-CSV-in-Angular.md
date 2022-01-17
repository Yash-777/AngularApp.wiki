<img src="https://user-images.githubusercontent.com/4659608/37036392-9bf53686-2160-11e8-95fc-bbab638d7d60.png" alt="angularjs_logo" width="185px;"> [angular-csv-ext `npm install --save angular-csv-ext`](https://www.npmjs.com/package/angular-csv-ext), [angular7-csv `npm install --save angular5-csv`](https://www.npmjs.com/package/angular7-csv)

```css
:host { width" 100%; } // export-csv.component.css
.export-selection {
    float: right;
    margin-bottom: 10px;
    cursor: pointer;
}
```

```html
<div class="export-selection"> <!-- export-csv.component.html -->
    <label>Download CSV</label>
    <mat-icon matTooltip="Export to CSV" (click)="exportToCSV_Fun()">file_download</mat-icon>
</div>
```

```ts
// export-csv.component.ts
import { Component, OnInit } from '@angular/core';
import { AngularCsv } from 'angular7-csv/dist/Angular-csv'

@Component({
  selector: 'export-csv',
  templateUrl: './export-csv.component.html',
  styleUrls: ['./export-csv.component.css']
})
export class ExportCSVComponent implements OnInit {
    @Input() fileName: any;
    @Input() csvOptions: any;
    @Input() dataFields: any;    // Entire Data
    @Input() displayFields: any; // Data Fields to Display
    
    displayField_Rows = [];
    
    constructor() { }
    ngOnInit()    { }
    
    exportToCSV_Fun() {
        if (this.displayFields) {
            this.setExportDisplayFields(this.dataFields, this.displayFields);
        } else {
            this.displayField_Rows = dataFields;
        }
        
        new AngularCsv(this.displayField_Rows, this.fileName, this.csvOptions);
    }
    
    setExportDisplayFields(dataFields: any, displayFields: any) { // useHeader = only fields listed in header will be exported in CSV
        this.displayField_Rows = [];
        
        for (let element of dataFields) {
            let field_row = {};
            for (let field_column of displayFields) {
                if ( element.hasOwnProperty(field_column) ) {
                    
                    if ( element[field_column] === null || element[field_column] == null ) {
                        field_row[field_column] = ''; // nullToEmptyString = all null values will be changed to empty strings
                    } else {
                        field_row[field_column] = element[field_column];
                    }
                }
            } // displayFields
            
            this.displayField_Rows.push(field_row);
        } // dataFields
    }
}
```

----

> [Export to CSV in Angular : CustomerComponent](https://www.code-sample.com/2019/02/angular-7-export-to-csv-pdf-excel.html)

```ts
@Component({
  selector: 'app-customer',
  templateUrl: './customer.component.html',
  styleUrls: ['./customer.component.css']
})
export class CustomerComponent implements OnInit {
    exportCSVFileName = 'MyCSVFileName';
    csvOptions_Component = {
        fieldSeparator: ',',
        quoteStrings: '"',
        decimalseparator: '.',
        showLabels: true,
        showTitle: true,
        title: 'Your Holiday List :',
        useBom: true,
        noDownload: false,
        headers: ["Holiday ID", "Holiday Date", "Holiday Comment", "Holiday Status"]
      };

    dtHolidaysToDisplay : ["Holiday ID", "Holiday Date", "Holiday Comment"]; // No need of status header in Downloaded file
    dtHolidays :any;

    ngOnInit() {  //Your data for download in csv file.
     this.dtHolidays =[
      {"id": 101, "Holiday_Date": "21/02/2019", "Holiday_Comment": "company holiday calendar of 2019. ", "Holiday_Status": "Active"},
      {"id": 102, "Holiday_Date": "22/02/2019", "Holiday_Comment": "company holiday calendar of 2019.", "Holiday_Status": "Active"},
      {"id": 103, "Holiday_Date": "23/02/2019", "Holiday_Comment": "company holiday calendar of 2019.", "Holiday_Status": "Pending"}
      
     ]
    }
}
```

```html
<export-csv
 [fileName]="exportCSVFileName"
 [csvOptions]="csvOptions_Component"
 [dataFields]="dtHolidays"
 [displayFields]="dtHolidaysToDisplay"></export-csv>
 
<export-csv
 [fileName]="exportCSVFileName"
 [csvOptions]="csvOptions_Component"
 [dataFields]="dtHolidays"></export-csv>
```

