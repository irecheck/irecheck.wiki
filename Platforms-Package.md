# Platforms Package #

## Overview ##
This package stores files related to QTrobot behavior control, including behavior text files and python code.

## Nodes ##
* *&lt;flask_interface&gt;*

    &lt;This package is called by the flask server, so it belongs to the same rosnode as the interface.&gt;

    * &lt;gesture_name&gt;: &lt;str&gt; - &lt;name of gesture&gt;
    * &lt;speed&gt;: &lt;float&gt; - &lt;speed of gesture&gt;
    * &lt;emotion&gt;: &lt;list&gt; - &lt;list of emotion name&gt;
    * &lt;speech&gt;: &lt;list&gt; - &lt;list of speech sentences&gt;
    * &lt;fname&gt;: &lt;str&gt; - &lt;first name of patient&gt;


    * &lt;/qt_robot/speech/say&gt; (&lt;publisher&gt;): &lt;str&gt; - &lt;publish the sentence that robot need to say&gt;
    * &lt;/qt_robot/emotion/show&gt; (&lt;publisher&gt;): &lt;str&gt; - &lt;publish the sentence that robot need to say&gt;
    * &lt;/qt_robot/gesutre/play gesture_play&gt; (&lt;client&gt;): &lt;'name'(str), 'speed'(float)&gt; - &lt;play the gesture&gt;
    * &lt;/qt_robot/motor/home home&gt; (&lt;client&gt;): &lt;'part'(list)&gt; - &lt;go back to the home pose&gt;

## Usage ##
* *&lt;Modification before use&gt;*

     Modify the absolute path on ligne 54 according to the path that you save the folder of "comportement" in your workspace:
      
       f = open("/home/jennie/irecheck/iReCheck/QT_ws/src/irecheck/platforms/comportement/"+name+".txt", "r")
* *&lt;connect to qtrobot&gt;*

     Connect your computer and robot according to the [manual of QTrobot](https://docs.luxai.com/user-manual/),especially the 8th part.

* *&lt;clone the repotory of irecheck_qtrobot_addons in the robot&gt;*
     
     Connect to the qtrobot's wifi, and then follow these steps:
 
       $ git clone https://github.com/irecheck/irecheck_qtrobot_addons.git
       $ scp -r ~/yourpath/irecheck_qtrobot_addons/emotions qtrobot@qtrobot:~/robot/data/
       $ scp -r ~/yourpath/irecheck_qtrobot_addons/gestures qtrobot@qtrobot:~/robot/data/
* *&lt;run flask server&gt;*

     This program is called by the flask server, so you need run the flask server program in the interface folder of the irecheck package.

       $ cd /yourworkspace/src/irecheck/irecheck/interface
       $ python flask_test_server.py
* *&lt;open the WOZ interface&gt;*

     Check your ip adresse by 
      `$ ifconfig`.
     Then open a web browser, entry the adresse: `YourIp:5000`. You will see the WOZ interface.
     

## Dependencies ##
* &lt;flask&gt;: &lt;More information in [Flask website](https://flask.palletsprojects.com/en/1.1.x/)&gt;

       $ pip install Flask
