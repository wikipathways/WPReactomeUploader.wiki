Note: the documentation below was Tested with:
* Eclipse IDE (2019-03), 64 bit, Linux (Ubuntu). Please use UTF-8 encoding (this is automated in Linux, for Windows see ***).

1. Download Eclipse, one of the Java developers versions ([download Neon 3](https://www.eclipse.org/downloads/packages/eclipse-ide-eclipse-committers/neon3))). ([other versions](https://www.eclipse.org/downloads/packages/release/neon/3))

2. Either work with the command line, or download Github Desktop ([download](https://desktop.github.com/)).

3. Fork the WPReactomeUploader github repository to your own account, click on "Clone or Download" (green button).

4. In the toolbar of Eclipse, click on FILE/Import/General/"Existing Project into workspace” and click next.

![image](https://user-images.githubusercontent.com/26277832/57802182-b25ee600-7755-11e9-803f-b85c0b1f8730.png)

5. Browse to the folder where your local installation of the repository is saved and select it. All folders and files will be shown in the main field of this page.

6. Click on finish.

7. The different folders from the github repository should now appear on the left in your workspace (under package explorer).



*** In Eclipse in the appropriate workspace, click on 'Window' -> 'Preferences'.
In the search field, enter encoding. Click under 'General' on 'Workspace'.
Set at 'Text File Encoding' (bottom left) UTF-8 under 'Other'.

![image](https://user-images.githubusercontent.com/26277832/94447956-b0f75780-01aa-11eb-9202-0aca7fbc65ee.png)


8. In order to run the upload script, you have to have to input several arguments in Eclipse. Click on arrow next to the green run button (See image below), and select Run Configuration...

![image](https://user-images.githubusercontent.com/26277832/57802485-56e12800-7756-11e9-8ad5-c63152cab9f4.png)

9. Select Java Application, double click.

![image](https://user-images.githubusercontent.com/26277832/94449707-ae95fd00-01ac-11eb-837f-5908afe0a9a0.png)


10. Add the requested arguments (1-6; second tab in the Run Configurations Panel), each on a new line, click Apply and then Run.

![image](https://user-images.githubusercontent.com/26277832/94909544-9cb1a400-04a3-11eb-969f-d80162922ec3.png)


