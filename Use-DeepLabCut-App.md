<!-- 04_Use_DLC.md -->

# DeepLabCut v3.0.0.rc1 (PyTorch)

## (❗ under construction, ready soon 😄 )

## Typical session

### Start

![image](https://github.com/user-attachments/assets/8dd39e42-0474-44da-a783-687a23d53151)

```bash
#Source to and activate the environment
source activate DEEPLABCUT

#Run the app
python -m deeplabcut
```

hit "skip"

![image](https://github.com/user-attachments/assets/c77251e7-2c12-430e-918f-d317baedd257)

Before creating a new project, navigate to your browser to your cloud storage of choice, where you data will live (e.g., Microsoft OneDrive, Google Drive)

### Import Data
- Open Browser
- Copy your cloud directory URL
- Login with Credentials

![image](https://github.com/user-attachments/assets/7f5da00b-6efb-4e78-bebb-96c684079002)



![image](https://github.com/user-attachments/assets/a6549c55-b1a0-484d-b640-30d2d1c710a2)

1. Download your videos (either by checking a bunch individually, or a whole file
2. It will download as a zip can then click on your downloads in your browser and see that zip. You can then open your downloads in your file explorer and be taken to the location
![image](https://github.com/user-attachments/assets/b9c994a0-34f2-4060-bf5c-95ee200a4336)


3. Once in your file explorer, right click on the zip folder to rename (if it doesn't already have a name that you are comfortable with) -> give them a naming convention suggestions

![image](https://github.com/user-attachments/assets/85f07744-8065-4202-9d23-668654da7439)


4. Right click off to the side (but still in the file explorer), click "Open Terminal Here" (so that it opens in your downloads directory). 

![image](https://github.com/user-attachments/assets/cbc2f3b7-ab9d-4903-9060-9fbff90ba5f5)

A terminal should open. Type: ```unzip your_zip_folder_name.zip -d ~/Desktop/your_zip_folder_name  ``` where "your_zip_folder_name" is whatever you named it to in the previous step. Hit enter

5. You should now have a folder on your desktop with the videos you are interested in

![image](https://github.com/user-attachments/assets/85678459-14d4-40b1-80bc-996c8228053c)


### Create project

![image](https://github.com/user-attachments/assets/8a1d57c0-2ead-44b6-9db0-80ed2ffd76fa)

Number of cameras is likely one. Multi animal project is at your discretion

For importing your videos click "Browser Folders" or drag and drop from your file explorer that is open from the last step

Next you will have to edit the projects config.yml in order to specify what animal parts or static objects the app needs to know about:

![image](https://github.com/user-attachments/assets/4d8139ec-db23-4a78-9687-ad3c2d9e247a)


![image](https://github.com/user-attachments/assets/89d6c024-4487-4447-9768-67143d7d9545)

![image](https://github.com/user-attachments/assets/e2498070-b057-4c1a-9a94-8b329ebdfe7d)


Hit ctrl + S to save that config.yml file

![image](https://github.com/user-attachments/assets/69191192-109c-4cb6-9dfa-a0dbabc9f1d4)


Then select the videos of interest, specificy the file type (e.g., ".mp4") and then hit "Extract Frames" to the righthand side of the app window


### Label frames
### Train network
### Evaluate
### Batch predict
### Analyze
### Save Data
- Save Labeled Frames/ Video if you want
- Save Model (H5) to re-use it
- Save CSV (raw + modified)
### Shut down your cloud instance

