Welcome to the wdalv_config wiki!
# Terminologies
* **Config**: ALV Configuration model
* **Standard Config**: Config model defined by application developer in code
* **Wrapper Config**: Config model defined using ALV Configurator App
* **Config Variant**: Variant of config model defined using ALV configurator which is specified by qualifiers or screen size. This can be used for role based provisioning of configs. ROLE-A see's all the columns. Role-B see's restricted number of columns. Or variant can be based on screen sizes. Show all columns for higher resolution monitors, show less columns for laptops. 
* **Parent Component**: Main component of the business application which makes use of ALV component for showing tabular data
* **ALV Component**: SAP standard ALV component which is used by Parent Component 
* **ZALV Component**: Component that does the magic of changing the ALV as per wrapper config. Usage of ZALV component is defined in Parent Component. 

### Supported Features
1. Configure table settings (IF_SALV_WD_TABLE_SETTINGS)
2. Configure standard settings ( IF_SALV_WD_STANDARD_SETTINGS)
3. Columns settings (IF_SALV_WD_COLUMN_SETTINGS)
4. Function Settings (IF_SALV_WD_FUNCTION_SETTINGS)- for provisioning new functionalities.
5. Multiple Config Variants. Correct config variant is picked based on qualifiers which are passed by Parent component.
5. Use original run time value and ignore configurator value. This works at config field value level. For example - you can choose to use original runtime value of column visibility as per standard Config and not made a decision while creating Wrapper config. This is simply done by right clicking the field and selecting from context menu. 
6. Delete column via wrapper config

## Supported ALV Functions
1. **Custom Excel Export**: Export only the filtered records, Enhance exported data via function module exit. 
2. **Full Screen Mode**: Convert ALV to full screen display where table takes complete hight and width of the available browser area.
3. **Records Counts**: Shows record count (respecting filter)