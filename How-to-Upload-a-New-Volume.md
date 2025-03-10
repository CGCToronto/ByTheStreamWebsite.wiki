# Overview
This document explains the process of uploading a new volume from start to finish. You will find all the details you need in order to upload a new volume.

## Clone this Repo to Your PC
First step is to clone this repository to your computer if you haven't done so. If you already have this repo on your computer then skip this step.

## Download all the .docx files and images to your local drive.
### .docx Files
Move all the .docx files into a folder of your choice and make sure that they are all named with the following convention: `[ARTICLE_INDEX]_[NAME]_[CHARACTER_VERSION].docx`

For example, in your folder it should have something that looks like this:
```
|-- your-folder
        |-- 1_prayer_s.docx
        |-- 1_prayer_t.docx
        |-- 2_lixiuquan_s.docx
        |-- 2_lixiuquan_t.docx
        ...
```

### Image Files
Move all the images into this folder: `[REPO_DIR]/public/content/volume_[VOLUME_NUMBER]/images/`, and make sure that they also follow the same naming convention: `[ARTICLE_INDEX]_[NAME]_[IMG_INDEX].[IMG_EXTENSION]`.

For example, if your repository directory on your computer is `D:/ByTheStreamWebsite`, and you are uploading volume 81, then your folder should look like this:
![image](https://github.com/user-attachments/assets/7d6ee230-3d12-44cb-962b-c77d28b302ad)

## Open Upload Utility Application
For the following steps, you will need to run an application from the repository called `Xishuipang Upload Utility.exe` to complete. This application simplifies a few steps along the uploading process. The upload utility application can be found here: `[REPO_DIR]/public/UploadUtility/Xishuipang Upload Utility.exe`. Run the application and it should look like this:

![image](https://github.com/user-attachments/assets/21e26b7c-3f78-4745-8e5b-c8d90f8f43b6)

> Note: If the application can't be started, you might need to install .NET core library on your PC in order to proceed, please reach out to your project > IT to resolve this issue.

### Folder Paths Quick Set
Enter the volume number to be uploaded and press the **Quick Set** button to quickly set all the folder paths for the following steps. For example, if you are uploading volume 81, simply change the volume number to 81:

![image](https://github.com/user-attachments/assets/5ff1de47-8bd4-497e-b280-bcc2591d0dd0)

Notice the path changes in the following fields.

## Convert .docx files to text files
- Enter the folder path of the folder where you put all the .docx files earlier, you can use the **...** button on the right to select the folder using the File Explorer.
- Assuming you've used the **Quick Set** button to set the paths, you should see the destination direction for .txt files already filled.
- Press the **Convert .doc to .txt** button for the conversion, it will take a short while and you will see a popup indicating a successful conversion.

![image](https://github.com/user-attachments/assets/a322caf5-8a1a-404f-bf79-c41d40c04c7c)

## Pre-processing text files
Once the conversion is complete, press **Open Text Files Folder** button to open the folder from the File Explorer, verify that you have all the .txt versions of the .docx files that you had before, and the filenames of the text files match with the filenames of the doc files:
```
1_prayer_s.txt
1_prayer_t.txt
2_lixiuquan_s.txt
2_lixiuquan_t.txt
...
```

![image](https://github.com/user-attachments/assets/ce85c865-e11c-4f36-b48b-3d68d8ba74e3)

Open all of the text files one by one and clean them up (This step can be made easier by using **VSCode**) and make sure that they all follow the same format:

```
{category}
{title}
{author}
{content}
```

For example:
```
牧师分享
灵命塑造的基本操练
文牧师

内容如下。。。。。。
```

This step prepares the text files to be parsed by a JSON parser. Please make sure that they follow this format exactly. Otherwise you will have a rough time fixing them in the JSON files later, which is much harder to do.

There are plenty of examples of the previous volumes that you can follow in the `[REPO_DIR]/public/text` folder.

## Insert image tags in text file
Add image tags in all the text files. Assuming that you copied all the necessary images into `[REPO_DIR]/public/content/volume_[VOLUME_NUMBER]/images/`, add the image tag to where you want the image to be located within the article.
```
normal text
normal text
<[IMAGE-FILE-NAME],[DESCRIPTION]>
normal text
normal text
```

For example:
You want to add an image named "cross.jpg" to show in an article named "1_prayer_s.txt", simply open "1_prayer_s.txt" in your favourite text editor, navigate to where you want the image to be added, and add the image tag there:

1_prayer_s.txt:
```
刊首语
心灵祷告
编辑同工组
<cross.jpg>
我们在天上的阿爸父，来到你面前我们感谢赞美你！虽然今年一开始我们就遇到前所未有的灾难和痛苦，但我们相信一切都在你的掌管当中。
人们期待着2020年的到来，世界会好转，人们会有更多的享受。新年伊始一个个震惊人心的消息，让人们陷在恐慌和担忧当中。美国袭击了伊朗高官，人们在担心世界局势，会不会有战争或恐怖事件；惊魂未定又爆发了新冠病毒，几十天的时间，一次没有硝烟的战争震动了全球。先是中国接着是全世界范围，都被这人眼不能见，科学家也不认识的小小病毒搞得不知所措。慌乱的人们又发出了与瘟疫一样泛滥的各样信息，人们生活在恐惧和混乱当中。
天父，当人恶贯满盈的时候，你震怒的刑罚会彰显你的公义。这些灾难和痛苦是要人从沉迷的罪中之乐中看到，当人悖逆你正道的时候，离弃你的例律典章的时候，是要承担错误选择的后果的。你盼望人能认罪悔改，重新回到你的公义和圣洁，享受你给我们的平静安祥的日子。
主耶稣说：“在世上你们有苦难，但你们可以放心，我已经胜了世界。”“我留下平安给你们，我将我的平安赐给你们。我所赐的，不像世人所赐的；你们心里不要忧愁，也不要胆怯。”
天父，我们在你面前祈求。为你的儿女们，向你祈求，让我们不管面对怎样的环境，都坚定的站在主耶稣的磐石上，让圣灵带领我们按圣经的教导过每一天的日子，掌管我们的所思所想所言所行。
求你让我们软弱的被你刚强，不忘主耶稣给我们的大使命，要把耶稣基督拯救世人的信息传递出去，让人们听到罪得赦免，重生得救的好消息。
为还没得救的人们，向你祈求，求你的怜悯临到他们。打开他们心灵的眼睛和耳朵，苏醒他们的灵魂，让他们有一颗谦卑受教的心。愿意聆听你的话语，并愿意接受主耶稣做他们的救主和生命的主，重生得救，成为你的儿女。
我们这样的祈求祷告是奉主耶稣得胜的名求！阿们！
```

"cross.jpg" must be inside `[REPO_DIR]/public/content/volume_[VOLUME_NUMBER]/images/` directory.

If you want to add a description underneath the image, simply append the description like this:
```
<cross.jpg,图上为本文作者>
```

## Add a metadata.txt file
Create a new `metadata.txt` file in `[REPO_DIR]/public/text/volume_[VOLUME_NUMBER]` directory.

Add the following lines to `metadata.txt` file:
```
theme_simplified: 大使命的对象——主的门徒
theme_traditional: 大使命的對象--主的門徒
theme_english: Recipients of the Great Commission—Disciples of Christ
year: 2020
month: 4
```

Replace each field with the actual data for that volume. 

This file is very important in the parsing process!!! They will be inserted in the final JSON files.

In the end, your folder should look like this:

![image](https://github.com/user-attachments/assets/a95d6bc7-1517-4b2d-ac9e-b46e9a1aa509)

## Convert processed txt files to JSON files
Once you complete the previous steps, go back to the Upload Utility application, and press the **Convert .txt to .json** button, it will parse all the text files that you processed to JSON files, and store them in another folder. The default destination for the JSON files are in `[REPO_DIR]/public/content/volume_[VOLUME_NUMBER]`. If you used the Quick set option in the Upload Utility application previously, the directory should be set automatically.

Once the process is completed, it should look like this:

![image](https://github.com/user-attachments/assets/47f56480-0fdf-461f-b9f5-00f08820b548)

Press Ok to close the popup window.


Use the arrow button on the right to quickly open the folder that contains all the JSON files in the File Explorer

![image](https://github.com/user-attachments/assets/45a7388f-d715-4ed0-9452-04110b5d8462)

Verify that you have successfully converted all the text files to JSON files, you should be able to see a list of JSON files, with the same name as the text files, plus two table of content JSON files, one in simplified Chinese and the other in traditional Chinese.
```
1_prayer_s.json
1_prayer_t.json
...
table_of_content_s.json
table_of_content_t.json
```

## Push all the JSON files to MongoDB
Once you have verified that all the JSON files are parsed correctly, use the **Upload to MongoDB** button to upload all the JSON files to MongoDB:

![image](https://github.com/user-attachments/assets/2a4987d5-4425-4382-9da2-eedb211da3a4)

This pushes all the JSON files we just created to MongoDB so that they will be available online for other people to see. After this step, if you visit www.xishuipang.com, you should be able to see the volume that you just uploaded showing up in the website. But at this time, notice that the articles are there, but the images are missing, don't panic and the next step will fix this up.

## Commit and Push to GitHub
Since the images are stored in the repo, we need to commit all added the images into the repo, and push the new commit to the Master branch of the repo in GitHub. For your convenience, simply add all the newly added files and commit, it should be fine, as long as the images are added as well. Use any command line consoles, or even **VSCode** to run the following commands from repo's root directory:

```
$ git add .
$ git commit -m "Upload volume ..."
$ git push
```

ByTheStreamWebsite repo has the auto deployment setup on the Master branch to automatically deploy the changes to Heroku, which is where our website is hosted. Images are stored statically in the website repo, that's how the images are retrieved and rendered on the webpages.

Once you have pushed the commit to GitHub, simply wait for 5-10 minutes to wait for the auto-deployment process to complete.

## Check for a Successful Upload
Once you have completed all the above steps, simply go to **www.xishuipang.com** to verify that all the articles are uploaded correctly, all images showing up, all articles have the correct title, category and author names, also check that the traditional Chinese versions are also uploaded correctly. If there are errors that need to be fixed, you would need to fix the content in the text files, convert the text files to JSON files again, and then re-upload to MongoDB using the Upload Utility.

If not, you are done and congratulations.