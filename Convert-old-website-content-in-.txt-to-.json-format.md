# How to convert .txt files to .json files
All the content from the old website is stored in `public/old_articles` folder as text files. In order for the new website to use them, we need to convert them into JSON files.

Use the `old_to_new_content_converter.py` script in the `public/script` to do so.

# Instruction
#### 1. Update text files
Before you convert them, please make sure that all the text file follows this format:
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
Sharing from 
```
#### 2. Go to the `public/script` folder.
#### 3. Run the following command:
```
   python old_to_new_content_converter.py ../old_articles/volume_{n} ../content/volume_{n}
```
This command will convert all text files found in the `public/old_articles/volume_{n}` folder to JSON files and store them into `public/content/volume_{n}`

#### 4. Update the `public/content/volume_list.json` to include the converted folder
```
{
   "id":"{n}",
   "name":"{name of the volume}",
   "date":"{date of the volume}",
   "caption":"{description}",
   "folder":"volume_{n}",
}
```




