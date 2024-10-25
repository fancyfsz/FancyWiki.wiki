https://www.geeksforgeeks.org/jenkins-and-git-integration-using-ssh-key/

1. 打包机上如果没有生成过ssh的密钥对（公钥/私钥），则生成一下（过程略）
2. 将公钥添加到 github/gitlab 的账号里面。（过程略）
3. 将私钥添加到jenkins的凭据管理里面。
   - 从添加凭证的下拉框选择 `SSH Username with Private Key`
   - ID 不用填，添加完凭证这个值会自动生成，相当于该凭证的唯一标识
   - UserName填写随意，能标识这个SSH凭证即可
   - Private Key 勾选 Enter directy，把步骤1里面的私钥的内容粘贴到Key里面。

4. jenkins的 job 涉及到git 的部分，仓库地址注意填写SSH Url （路径是 git@开头的），Credentials部分选前面步骤创建的SSH凭证。

5. 执行jenkins打包进行测试，如果遇到 `Host key verification failed. `说明Host尚未添加到打包机 .ssh 下的 `known_hosts`文件里面。

   在打包机上执行下 git clone your-repository-ssh-url 会提示你去添加的，yes即可。
