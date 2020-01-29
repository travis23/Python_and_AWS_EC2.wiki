Python code can be run on a remote AWS EC2 instance using PyCharm Professional as a local interface. Why would you want to do this? This allows you to stay in the familiar PyCharm IDE while using remote resources of your choice to run the Python code. 

As a starting point see https://minhoryang.github.io/en/posts/connect-aws-ec2-instance-with-pycharm-professional/

An open question is how to get files created remotely on the EC2 instance to the local machine in an automated way. Dropbox? https://serverfault.com/questions/796792/how-can-i-sync-files-between-my-workstation-and-ec2-without-having-to-log-my-ec2 And https://www.dropbox.com/install?os=lnx. With Python api https://www.dropbox.com/developers/documentation/python#overview
