# Terraform AWS Nextcloud

為想在 AWS 自架雲端硬碟的人，用 Terraform 建立一台 EC2 與一顆 200 GB 磁碟，並以開機腳本安裝 Nextcloud 的設定範例。

**目前狀態：這份設定預期無法直接部署。** 部分 Terraform 語法與 AWS provider 的規格不符，開機腳本的 PHP 版本也不一致，修正前請把它當成參考。詳見 [限制](#限制)。

## 為什麼做這個

Nextcloud 可以在自己的主機上提供檔案同步與分享。
手動建立主機、磁碟、防火牆和網站設定的步驟多，也不容易重現。
本專案嘗試把這些步驟寫成 Terraform 設定與一份開機腳本，並把檔案放在單價較低的 sc1 磁碟。

## 會建立的資源

共 5 個 AWS 資源，預設區域是 `ap-northeast-1`，使用該區域的預設 VPC：

| 資源 | 內容 |
|---|---|
| `aws_instance` | 預設 `t3.nano`，配置公有 IP |
| `aws_ebs_volume` | 200 GB sc1，用來存放 Nextcloud 資料 |
| `aws_security_group` | 開放 TCP 22、80、443 |
| `aws_iam_role` | 給 EC2 使用，沒有附加任何權限 |
| `aws_iam_instance_profile` | 連結上述角色 |

**費用：** EC2、200 GB 磁碟與公有 IPv4 位址會持續計費，關機後磁碟仍會計費。尚未統計實際金額，部署前請用 [AWS Pricing Calculator](https://calculator.aws/) 估算。

## 架構

```mermaid
flowchart LR
    U[瀏覽器] -->|HTTP 80| N[Nginx]
    subgraph EC2
        N --> P[PHP-FPM]
        P --> W[Nextcloud]
    end
    W --> D[(EBS sc1 200 GB)]
```

- `main.tf`：全部 AWS 資源與輸出
- `variables.tf`、`terraform.tfvars`：變數宣告與設定值
- `user_data.sh`：第一次開機時安裝 Nginx、PHP 與 Nextcloud

## 使用方式

需要 Terraform、已設定憑證的 AWS CLI，以及目標區域中已存在的 EC2 key pair。

1. 取得專案：

   ```bash
   git clone https://github.com/JW-Albert/Terraform-aws-nextCloud.git
   cd Terraform-aws-nextCloud
   ```

2. 編輯 `terraform.tfvars`：

   | 變數 | 說明 |
   |---|---|
   | `ami_id` | Ubuntu 22.04 的 AMI ID，必須屬於所選區域。可在 [Ubuntu 的 AMI 清單](https://cloud-images.ubuntu.com/locator/ec2/) 查詢 |
   | `key_name` | 已存在的 key pair 名稱 |

   `aws_region` 與 `instance_type` 有預設值，可視需要加入。`volume_size` 目前沒有作用，磁碟大小寫在 `main.tf`。

3. 檢查計畫：

   ```bash
   terraform init
   terraform plan
   ```

修正 [限制](#限制) 列出的問題、確認 `plan` 成功後，再執行 `terraform apply`。輸出的 `ec2_public_ip` 是主機位址，Nextcloud 設定在網站根路徑 `http://<ec2_public_ip>/`。

## 刪除資源

```bash
terraform destroy
```

**這會一併刪除資料磁碟和其中所有檔案，而且無法復原。** 執行前請先備份或建立 EBS 快照。

## 關鍵設計決策

- **資料放在獨立的 sc1 磁碟。** 單價比一般 SSD 低，適合不常讀取的大檔案。代價是隨機讀寫較慢，大量小檔案的操作會受影響。
- **使用單台主機與預設 VPC。** 設定少，容易理解。代價是沒有備援，主機故障時服務就會中斷。
- **不使用物件儲存。** 早期版本規劃把檔案放在 S3，目前的設定已改為 EBS，不建立任何 S3 資源。

## 限制

由設定檔確認：

- 沒有安裝或設定資料庫，Nextcloud 的安裝精靈無法直接完成。
- Nginx 只設定 HTTP。連接埠 443 有開放，但沒有憑證與 HTTPS 設定，登入密碼會以明文傳輸。
- `user_data.sh` 把 PHP-FPM 路徑寫成 7.4，而 Ubuntu 22.04 提供的是 8.1。
- EC2 沒有指定可用區，可能與磁碟不在同一區而無法掛載。
- SSH 對所有位址開放，部署前請縮小來源範圍。

依 AWS provider 規格判斷，尚未執行 `terraform plan` 確認：

- `ebs_block_device` 不接受 `volume_id`，掛載既有磁碟應改用 `aws_volume_attachment`。
- 安全群組的 `ingress` 與 `egress` 使用清單寫法，但缺少這種寫法需要的欄位。
- `t3` 系列的磁碟裝置名稱通常不是 `/dev/xvdb`，格式化與掛載可能失敗。

沒有部署成功的紀錄，因此不應用來存放真實資料。

## 附帶檔案

`terraform_1.11.4_windows_386/` 是 HashiCorp 發布的 Windows 版 Terraform，適用其資料夾內的 `LICENSE.txt`。建議改從 [官方網站](https://developer.hashicorp.com/terraform/install) 安裝適合自己系統的版本。
`terraform_init.bat` 會依序執行 `terraform init` 與 `terraform apply`，請先完成上述檢查再使用。
