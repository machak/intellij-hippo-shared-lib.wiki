## Install plugin

***

Download: 
[https://github.com/machak/intellij-hippo-shared-lib/blob/master/hippo-shared-libs.jar](https://github.com/machak/intellij-hippo-shared-lib/blob/master/hippo-shared-libs.jar)
 and drop it into **"~/.IntelliJIdea/config/plugins"**
directory.


***

# Configuring hippo project deployment in an external tomcat:

### Maven config: 
Make sure below setting is not active (**Use maven output directories**). see also: [http://youtrack.jetbrains.com/issue/IDEA-103616](http://youtrack.jetbrains.com/issue/IDEA-103616)

![project settings](https://github.com/machak/intellij-hippo-shared-lib/raw/master/screenshots/maven-settings.png)

### Project config: 
Change output directories of exploded artifacts, e.g. below is example of hippo-site artifact: 
![project settings](https://github.com/machak/intellij-hippo-shared-lib/raw/master/screenshots/project-artifact-settings.png)

## plugin config:

### Application wide setting(s):
![app settings](https://github.com/machak/intellij-hippo-shared-lib/raw/master/screenshots/application-settings.png)

### Project setting(s) (override of above, application wide settings):
![project settings](https://github.com/machak/intellij-hippo-shared-lib/raw/master/screenshots/project-settings.png)