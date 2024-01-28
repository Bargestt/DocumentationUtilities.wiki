    

### Getting Started
1. Simply add HintStruct to any blueprint you wish to document
![image](https://github.com/Bargestt/DocumentationUtilities/assets/13734283/fb4536c5-a083-4c87-8848-35dba7e7132c)

2. Define how your hint will look by setting the text source and the tooltip source
   - You can select from where the hint data will be collected
     - PropertyValue - Enter manually in the text field
     - PropertyTooltip - From the tooltip containing this hint
     - ClassTooltip - Class Description
     - FirstValidTooltip - Finds first non-empty Class Description
     - NativeClassTooltip - Native Class Description
3. Optionally setup link. Usually, it is a reference to Class or direct HTTP link
   - It's recommended that all links are handled through Settings and FHintStruct contains data to be used as key only
   - Current link actions
     - Open URL
     - Open Asset
![image](https://github.com/Bargestt/DocumentationUtilities/assets/13734283/2cb2cb81-b649-472e-85ea-1be8aba420fd)



To use in C++ Simply add the following line to any class you wish to document

    #if WITH_EDITORONLY_DATA
    UPROPERTY(EditAnywhere, Category = "")
    FHintStruct Hint = FHintStruct().Hint(EHintSource::PropertyTooltip).Tooltip(EHintSource::ClassTooltip).Link(this);
    #endif