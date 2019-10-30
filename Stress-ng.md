# インストール （Amazon Linux 2）

> sudo amazon-linux-extras install epel -y  
> sudo yum install stress-ng -y


# 使い方

例） 2 CPU に対して 80% の負荷を 10分間かける
> sudo stress-ng --cpu 2 -l 80 -t 10m