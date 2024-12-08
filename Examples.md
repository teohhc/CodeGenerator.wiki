All examples can be found in the Example directory

# Basic (10 mins read)
This demonstrates the code base needed without any customizations.

### Mandatory
Following must be provided:
1. Configuration file:
* Config sheet:  
![image](https://github.com/user-attachments/assets/9fa1ad50-6034-4d3e-85a9-4c8ef1bc06d2)
* MainSetup sheet:  
![image](https://github.com/user-attachments/assets/96753f14-65f2-4c08-a9b1-64412e842c4e)
* TemplateSet sheet:  
![image](https://github.com/user-attachments/assets/c39baf59-4de4-4f40-9449-3a90a3dbbaa1)
* Variables sheet:  
![image](https://github.com/user-attachments/assets/87682d29-719e-47fe-aa49-8752a2fd2499)

2. Reference file:  
* Gencode Marker start and end must be placed in the code to mark where the codes will be injected into.
* Two markers were created. TemplateBlockID, Repo, PhysicalDir, PhysicalFile in the TemplateSet (excel sheet) determines which marker block the template shall be injected into, belonging to which repo, physical directory and file. 
![image](https://github.com/user-attachments/assets/41e44aec-abd0-4a52-ba54-a3e2131cfbf5)

3. Template files:  
* This template uses the reserved word "##BLOCK##" as the name for the dataset.  
![image](https://github.com/user-attachments/assets/ee1277c4-1969-4c21-9d20-af6c02ff272a)
* This template uses the lookup method to resolve the variable that is on the Variable (excel sheet) based on the "Num" provided in the template.
* The "Num" is the second parameter in "##RESOLVEVAR([param1],[param2])##".   
![image](https://github.com/user-attachments/assets/0368e95d-3dac-45f2-9a5c-521b223ecdd7)

### Output
* This is the original source code before being replaced with the generated code.  
![image](https://github.com/user-attachments/assets/d621917b-f40e-4c81-8834-407cebbad941)
* The generated code for this example is a SAS program.  
![image](https://github.com/user-attachments/assets/0f1b50bd-36d5-4472-810d-bd3c8a6acbef)
* The "%put" in the template generated the output in the log.  
![image](https://github.com/user-attachments/assets/aec4ae5a-f249-47a6-b066-d2896c272c68)

### Bare Code Explained
* Import the necessary python libraries.  
![image](https://github.com/user-attachments/assets/e6284c5d-326f-4cb7-b2c2-7219201adad8)
* Import of the custom CodeGenerator libraries.  
![image](https://github.com/user-attachments/assets/a865f198-9e9e-4293-af12-23f417cc7616)
* The main routine.
![image](https://github.com/user-attachments/assets/545933c3-4c64-4bdd-8d33-e9919d243d40)
* Dictionary setup for template comments.  
![image](https://github.com/user-attachments/assets/1cbd55f6-4a42-488f-8573-e18e7dd74b13)
* Parsing rule setup.  
![image](https://github.com/user-attachments/assets/ea9a02a4-6241-41db-87d4-af15a2301928)
* Containers to store the information used by the CodeGenerator.  
![image](https://github.com/user-attachments/assets/f36a1208-557a-4e24-8a71-78914b918372)
* Specify where the excel configuration file is.  
![image](https://github.com/user-attachments/assets/c2581bc6-d9f9-4d5b-941c-d07f7da18824)
* Initialization of file utility that comes with the CodeGenerator library.  
![image](https://github.com/user-attachments/assets/ffcf8e28-a602-41bb-b9c3-96e40e930f2a)
* Initialization of tree utility that comes with the CodeGenerator library.
![image](https://github.com/user-attachments/assets/bb8cf667-02f9-4fa6-929c-c80a2743ea81)
* Calling of the main routine.  
![image](https://github.com/user-attachments/assets/f56328a9-bb47-4cda-9892-cedb76c42397)