Currently, there is a lot of small scripts, configs, it's easy to lose in all of them. This is draft of new way of usage, that will make it more simple. Scripts will become packages, there will be only one script, that will be executed by user. Script's name is **image.py**

Main idea is to use it in this form:

```image.py action required_params optional_params```

Later, it will be de terminated, how to indicate, what params were passed to script.

Currently, there are bellow options:

```image.py samples path_to_original_image```
```image.py movement ```
```image.py estimate ```