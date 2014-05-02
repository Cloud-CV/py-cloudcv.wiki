Installation
--------------
To start using PCloudCV is easy. You can download PCloudCV using:  
https://github.com/batra-mlp-lab/pcloudcv/wiki/Setup  

You need to make sure you have redis-server installed and running before you can use the python APIs.

Please follow this link to install it:
[http://redis.io/topics/quickstart](http://redis.io/topics/quickstart)

Sample Application:
--------------------  
Steps to write a simple application using CloudCV APIs can be seen in run.py

1. Import PCloudCV class from pcloudcv module
    ```python
        from pcloudcv import PCloudCV
    ```

2. Start by creating a list containing three parameters:
    1. Full Path to Input Folder where all the images are present, leave it blank if you want to use    path mentioned in config file.
    2. Full Path to Output Folder where the results will be stored, leave it blank if you want to use path mentioned in config file.
    3. Algorithm that needs to be run. More information about the valid names are [here] [1]
```python
    list = ['','','ImageStitch']
```
3. Create a variable to store the full path to the config file. More information about config files [here] [2]. Also create a variable to mention whether you want to use APIs after logging in or not.
```python
    path_to_config_file = '/home/dexter/projects/vt/pcloudcv/pcloudcv/config.json'
    login_required = true
```
4. Create an object of the PCloudCV class
```python
    pcv = PCloudCV(path_to_config_file, list, login_required)
```
5. Start uploading images in the background using:
```python
    pcv.run()
```
6. The APIs will upload the result in the background. It will wait for results in the background so that your main application thread is not stuck. When the results are available, they will automatically be retrieved from the server and the resultant text file/image file will be downloaded.
__________________________________________
Complete Code
---------------
```python
from pcloudcv import PCloudCV
list = ['','','ImageStitch']
path_to_config_file = '/home/dexter/projects/vt/pcloudcv/pcloudcv/config.json'
login_required = true
pcv = PCloudCV(path_to_config_file, list, login_required)
pcv.run()

```
[1]: https://github.com/batra-mlp-lab/pcloudcv/wiki#functionalities "here"
[2]: https://github.com/batra-mlp-lab/pcloudcv/wiki/Config-File "here"