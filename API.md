# API Call Structure
Use the following API calls to get content from www.xishuipang.com server.

* To get a list of all the available volumes:
  ```
  http://www.xishuipang.com/volume/list
  ```

* To get the table of content of a particular volume:
  ```
  http://www.xishuipang.com/article/list?volume=<volume_number>&character=<simplified/traditional>
  ```
  Example: 
  ```
  http://www.xishuipang.com/article/list?volume=57&character=simplified
  ```

* Get article from a volume
  ```
  http://www.xishuipang.com/article/get?volume=<volume_number>&name=<article_id>&character=<simplified/traditional>
  ```
  Example: 
  ```
  http://www.xishuipang.com/article/get?volume=57&name=11_qa_s&character=simplified
  ```

* Get images:
  ```
  http://www.xishuipang.com/content/<volume_folder_name>/images/<image_file_name>
  ```
  Example:
  ```
  http://www.xishuipang.com/content/volume_57/images/0_prayer.jpeg
  ```

* Search text:
  ```
  http://www.xishuipang.com/search/get?text=<search_text>
  ```
  Example:
  ```
  http://www.xishuipang.com/search/get?text=圣经
  ```