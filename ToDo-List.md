# ToDo List

1. Fix code logic so the out put of the csv file is escaped correctly so each input article is represented by a single row line in the 
    .csv so all the articles are not combined in one row when imported.

2. Get Drupal Module Scaffolding developed.

3. Develop code to directly upload .zip import and parse .txt file into the node table by splitting the .txt file into 3 fileds and skip the .csv file creation step.

Field 1: Title - Parse the first line of the .txt file until the end of line and send that to the Title field of the Article Node.
Field 2: Body - Parse the rest of the .txt file content until the end of the file and send that to the Body field of the Article Node.
Field 3: Tag - Parse the name of the folder that the .txt file was contained in and send that to the taxonomy tag field in the Article Node.

Save the Article Node as Draft to allow editor the ability to review and approve and provide a UI element to set it to be Published with out editor review if user is logged in as editor.

Allow anonymous upload of articles as draft review only. Develop code to sanitize submission for malware and injected code payloads.

