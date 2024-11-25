The main module is designed to support the following local customization:
1. customized sheets
2. customized parsing rules
3. customized methods to support the parsing

The following are to be adhered:
1. configuration excel: genCodeCfg.xls
2. sheets on the excel:
* Config: configurable path
* MainSetup:
  + Mandatory columns (BlockName, PlaceHolder, CodeBlockID)
  + Additional columns can be added but each column is designed to point to a group of sheets (main sheet is without "-" and sub sheets will have the main sheet name before the "-": `<main sheet>, <main sheet>-<sub sheet>`)
* TemplateSet: mandatory
* Variables: mandatory sheet but optional to fill
