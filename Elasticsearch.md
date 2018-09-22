1.安装java环境（针对ubuntn）
sudo apt-get install openjdk-8-jdk(5.1.1版本建议安装)
sudo apt-get install default-jre(6.3建议)
2.下载支持中文版本的Elastic-search
下载地址：https://github.com/medcl/elasticsearch-rtf
wget https://github.com/medcl/elasticsearch-rtf/archive/master.zip
unzip master.zip
3.查询Elasticsearch的插件（进入安装目录）
./bin/elasticsearch-plugin list
4.将插件信息记录到临时文件中并去除ik插件
./bin/elasticsearch-plugin list > /tmp/1.log
sed '/analysis-ik/d' /tmp/1.log | xargs -I {} ./bin/elasticsearch-plugin remove {}