<!-- 03_Use_SLEAP.md -->

# SLEAP v1.4.1

**Official docs & videos first – skim or deep‑dive as needed**
* Docs: <https://sleap.ai/> :contentReference[oaicite:3]{index=3}
* Tutorial playlist: <https://www.youtube.com/playlist?list=PLwElhFbHA8zjl6X4_GBhf8K5WCRMQuivx> :contentReference[oaicite:4]{index=4}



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
![image](https://github.com/user-attachments/assets/b6113ca7-611f-41af-8ed1-830f365b26a4)

![image](https://github.com/user-attachments/assets/1ab24b7d-4084-43d1-afec-f0dbf26c8f3b)

![image](https://github.com/user-attachments/assets/04d8ed3d-9d35-45d8-a1ae-9a6e9392e21f)

![image](https://github.com/user-attachments/assets/8bc65fad-826c-41d2-b466-9ac566a04037)

![image](https://github.com/user-attachments/assets/af0b299d-7ca2-43ba-a780-c6ac3cfa456b)

![image](https://github.com/user-attachments/assets/54ad16b0-0c18-4c84-973b-dede0e5e10c2)






### Label frames

![image](https://github.com/user-attachments/assets/910dd1f9-95be-4b4e-a524-97d44706b225)

![image](https://github.com/user-attachments/assets/adc61769-9c01-41f6-befa-cf5cadb4b541)

![image](https://github.com/user-attachments/assets/9e6edfbb-cf95-4764-baf6-e23c32fc8fe7)

![image](https://github.com/user-attachments/assets/4d420914-a167-4548-9397-5df72038c1f9)

![image](https://github.com/user-attachments/assets/497c9ef1-1759-45cc-a9bb-a37011817ef2)

### Train network

![image](https://github.com/user-attachments/assets/22c7ffda-044d-4855-bf8a-5a0d57493d6a)

![image](https://github.com/user-attachments/assets/48afbc91-9186-4670-85c0-fe1e9f70f413)

### Evaluate
### Batch predict
### Analyze
### Save Data
- Save Labeled Frames/ Video if you want
- Save Model (H5) to re-use it
- Save CSV (raw + modified)
### Shut down your cloud instance
