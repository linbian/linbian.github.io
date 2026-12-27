# 添加新私钥到代理
# 如果是 Ed25519
ssh-add ~/.ssh/id_ed25519_bdc

# 检测是否成功
ssh -T git@github.com
