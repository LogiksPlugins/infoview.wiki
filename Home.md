Infoview files are form files with infoview field

### Infoview Field
+ groups : contains column name which creates tabs, contain group elements, defined under : Group Elements
+ script : loads JS scripts from APPROOT>js>infoview>
+ style : loads style css from APPROOT>css>infoview>



### Group Elements
+ label : Contains the display text for the group element
+ width : contains width of the tab
+ type : 
+ src : (infoviewTable)
+ vmode : contains mode in which tab displays(view,edit)
+ config : As per loaded src, this field value changes, but common parameters,  defined under : Config Elements



### Config Elements
+ type : defines the format from which data to be fetched(sql, php)
+ table : contains database table name from which form data should be fetched
+ cols : contains columns from defined table which need to be display in report
+ where : contains condition on table fields
+ uimode : contains format in which data to be displayed(single,grid)
+ colkey :
+ ref_id : 
+ ref_src :
+ ref_rule :

