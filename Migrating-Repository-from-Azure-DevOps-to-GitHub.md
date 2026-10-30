1. Find git `config` file in your repository
2. update the remote origin url

```
[remote "origin"]
	url = https://dev.azure.com/scsi-dev/scsi-dev-repo.git
	fetch = +refs/heads/*:refs/remotes/origin/*
```


```
[remote "origin"]
	url = https://github.com/ConnectifiedAus/cntf-tf-hcp-ado.git
	fetch = +refs/heads/*:refs/remotes/origin/*
```