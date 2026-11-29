---
title : "Tấn công tài khoản AWS (CloudTrail)"
date : 2024-01-01
weight : 2
chapter : false
pre : " <b> 5.5.2 </b> "
---

Tiếp theo, bạn mô phỏng một kẻ tấn công đã truy cập được vào tài khoản AWS và cố leo thang đặc quyền. Bạn tạo một IAM user dùng một lần, cấp cho nó `AdministratorAccess` và tạo cho nó một access key. Mỗi bước đều được CloudTrail ghi lại và được các luật CloudTrail của Detector kiểm tra.

{{% notice warning %}}
Hãy dùng một tên user chỉ để thử và xóa user đó ở cuối trang này. Không bao giờ gắn `AdministratorAccess` vào một user thật để thử nghiệm.
{{% /notice %}}

#### 1. Thực hiện các hành động đáng ngờ

```bash
# 1. Create a throwaway user
aws iam create-user --user-name logsentinel-test-user

# 2. Privilege escalation: attach AdministratorAccess (CRITICAL)
aws iam attach-user-policy --user-name logsentinel-test-user \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

# 3. Persistence: create an access key
aws iam create-access-key --user-name logsentinel-test-user
```

#### 2. Chờ CloudTrail gửi sự kiện

CloudTrail gửi sự kiện về CloudWatch Logs có độ trễ, thường khoảng **5 phút** và đôi khi tới 15 phút. Độ trễ này đến từ chính CloudTrail, không phải từ LogSentinel. Ngay khi sự kiện tới log group `/logsentinel/cloudtrail`, Detector xử lý chúng ngay lập tức.

Bạn có thể theo dõi log group trong lúc chờ:

```bash
aws logs tail /logsentinel/cloudtrail --follow --region ap-southeast-1 \
  --filter-pattern '{ $.eventName = "AttachUserPolicy" }'
```

#### 3. Kiểm tra cảnh báo

Bạn sẽ nhận cảnh báo Telegram và email cho:

| Sự kiện | Luật | Mức độ |
|---|---|---|
| `AttachUserPolicy` với `AdministratorAccess` | `IAM_POLICY_ATTACHED` | CRITICAL |
| `CreateAccessKey` | `IAM_ACCESS_KEY_CREATED` | HIGH |

{{% notice info %}}
Sự cố CloudTrail **không** tự động khóa theo IP. Người gọi AWS API thường là quản trị viên, một dịch vụ AWS hoặc một pipeline CI/CD, nên LogSentinel cảnh báo cho con người thay vì tự động khóa. Việc khóa IP chỉ áp dụng cho các tấn công vào ứng dụng web.
{{% /notice %}}

#### 4. Dọn dẹp user thử nghiệm

```bash
# List and delete the access key
aws iam list-access-keys --user-name logsentinel-test-user \
  --query "AccessKeyMetadata[].AccessKeyId" --output text
aws iam delete-access-key --user-name logsentinel-test-user --access-key-id <ACCESS_KEY_ID>

aws iam detach-user-policy --user-name logsentinel-test-user \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
aws iam delete-user --user-name logsentinel-test-user
```

#### 5. (Tùy chọn) Các luật CloudTrail khác

Detector có tổng cộng 13 luật CloudTrail. Ngoài hai luật trên, nó còn theo dõi các sự kiện sau. **Không** kích hoạt chúng trong tài khoản dùng chung hoặc tài khoản production:

| Luật | Mức độ | Kích hoạt khi |
|---|---|---|
| `ROOT_ACCOUNT_LOGIN` | CRITICAL | Bất kỳ lần đăng nhập console bằng root nào, thành công hay không (CIS AWS 1.7) |
| `CONSOLE_BRUTE_FORCE` | HIGH | 5 lần đăng nhập console thất bại từ một IP trong 5 phút |
| `CONSOLE_LOGIN_NO_MFA` | HIGH | Đăng nhập console thành công mà không có MFA |
| `MFA_TAMPERING` | CRITICAL | `DeactivateMFADevice`, `DeleteVirtualMFADevice` |
| `CLOUDTRAIL_TAMPERING` | CRITICAL | `StopLogging`, `DeleteTrail`. Luật này cũng kích hoạt một CloudWatch alarm (mục 5.8). |
| `KMS_KEY_TAMPERING` | CRITICAL | `ScheduleKeyDeletion`, `DisableKey` |
| `IAM_INLINE_POLICY_PUT` | HIGH | `Put{User,Role,Group}Policy` |
| `IAM_POLICY_VERSION_CREATED` | HIGH | `CreatePolicyVersion` |
| `IAM_TRUST_POLICY_CHANGED` | HIGH | `UpdateAssumeRolePolicy` |
| `IAM_LOGIN_PROFILE_CHANGED` | HIGH | `CreateLoginProfile`, `UpdateLoginProfile` |
| `IAM_USER_ADDED_TO_GROUP` | HIGH | `AddUserToGroup` |

{{% notice tip %}}
Ngoài `attack_sim.py` cho tấn công web, repository còn có `iam_tamper.py`, một script để mô phỏng tấn công vào tài khoản AWS.
{{% /notice %}}
