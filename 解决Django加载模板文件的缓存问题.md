Welcome to the zhaiworld.github.io wiki!
### 遇到的问题
Django项目运行中templates中的静态文件变更，但前端加载时仍然显示旧的文件内容。
### 初步分析
Django 启动了模板缓存。
### 解决办法
在settings.py文件中的OPTIONS配置添加如下配置：
`'loaders':[
                'django.template.loaders.filesystem.Loader',
                'django.template.loaders.app_directories.Loader',
            ],`
###原因
默认情况下，settings.py文件中的DEBUG设置为True(开发模式)时不会进行缓存模板。但是在生产模式下(即DEBUG=False)，Django启用了模板缓存。因为需要重启服务器以重新加载模板。

### 扩展
https://docs.djangoproject.com/en/2.1/ref/templates/api/#template-loaders