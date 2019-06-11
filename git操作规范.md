#修订规范：

1、branch分支厂商自行维护；

2、merge到master分支：在merge前需重新拉最新master分支做为基线创建merge-XXX（顺序累加，避免重复）分支进行一次性提交，需保证没有冲突。


#拉代码

git clone https://github.com/opensag/xxx.git


#创建并切换分支  ---不存在远程分支

git checkout -b test

​​#创建并切换远程分支 ----远程分支已经存在

git checkout -t origin/test

git pull

#修订并提交远程分支

vi test 

git add test

git commit -m "add test"

git push -u origin test

#merge到master分支

git checkout master

git merge test

git push origin master

#切换分支

git checkout test
