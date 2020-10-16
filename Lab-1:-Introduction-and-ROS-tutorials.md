# Intro to ROS 

#### Beginner Tutorial | Expect 60 minutes to finish

This blog serves as a cheat sheet of publisher & subscriber, service & client, it shows you the very basic pattern of these ROS Nodes. For line by line explanation, visit the following website:

- [Publisher & Subscriber](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29)
- [Service & client](http://wiki.ros.org/ROS/Tutorials/WritingServiceClient%28python%29)

## Create `beginner_tutorials` package

``` bash
$ cd ~/catkin_ws
$ catkin create pkg beginner_tutorials --catkin-deps roscpp rospy std_msgs
$ catkin build
```

## Create Publisher & Subscriber

### Publisher

``` bash
$ roscd beginner_tutorials
$ mkdir scripts
$ cd scripts
$ touch talker.py # create a python file named 'talker.py'
$ chmod +x talker.py # make it executable
$ code talker.py # we assume you're using VSCode editor
```

``` python
#!/usr/bin/env python2
# license removed for brevity
import rospy
from std_msgs.msg import String

def talker():
    pub = rospy.Publisher('chatter', String, queue_size=10)
    rospy.init_node('talker', anonymous=True)
    rate = rospy.Rate(10) # 10hz
    while not rospy.is_shutdown():
        hello_str = "hello world %s" % rospy.get_time()
        rospy.loginfo(hello_str)
        pub.publish(hello_str)
        rate.sleep()

if __name__ == '__main__':
    try:
        talker()
    except rospy.ROSInterruptException:
        pass
```

### Subscriber

```bash
$ roscd beginner_tutorials/scripts/
$ touch listener.py
$ chmod +x listener.py
```

``` python
#!/usr/bin/env python
import rospy
from std_msgs.msg import String

def callback(data):
    rospy.loginfo(rospy.get_caller_id() + "I heard %s", data.data)
    
def listener():

    # In ROS, nodes are uniquely named. If two nodes with the same
    # name are launched, the previous one is kicked off. The
    # anonymous=True flag means that rospy will choose a unique
    # name for our 'listener' node so that multiple listeners can
    # run simultaneously.
    rospy.init_node('listener', anonymous=True)

    rospy.Subscriber("chatter", String, callback)

    # spin() simply keeps python from exiting until this node is stopped
    rospy.spin()

if __name__ == '__main__':
    listener()
```

