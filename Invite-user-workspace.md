Khi mời user tham gia workspace thì kiểm tra email invite có 2 trường hợp xảy ra: 

* TH1: user đã tồn tại trong hệ thống của syncvote 
=> user được add vào workspace với role là editor bình thường.

* TH2: user chưa tồn tại trong hệ thống syncvote thì sẽ: 
 1. Gửi lời mời tới user qua email, khi gửi thành công đồng thời add thông tin user vừa invite vào bảng user_org. Xem code tại supabase/functions/invite-user-email/index.ts: 
```javascript
switch (env) {
      case 'local':
        baseURL = 'http://localhost:3001';
        break;
      case 'dev':
        baseURL = 'https://dev.syncvote.com';
        break;
      case 'product':
        baseURL = 'https://app.syncvote.com';
        break;
      default:
        baseURL = 'https://app.syncvote.com';
        break;
    }

    const redirectTo = `${baseURL}/set-password?email=${email}`;

    const { data, error } = await supabaseClient.auth.admin.inviteUserByEmail(
      email,
      { redirectTo }
    );

    //add member to user_org when invite
    if (data) {
      const infoMember = {
        org_id: orgId,
        user_id: data?.user?.id,
        role: 'MEMBER',
      };
      await supabaseClient.from('user_org').insert(infoMember).select();
    }
```
 2. Như vậy khi người dùng chưa chấp nhận lời mời thì sẽ hiển thị ra tại invite user workspace là `This email is not associated with an account` dựa vào field `confirm_email_at`. Nếu user click chấp nhận lời mời trong email thì sẽ thực hiện trigger `on_auth_user_updated` trên supabase đồng thời điều hướng người dùng đến đường dẫn `${baseURL}/set-password?email=${email}` theo như code ở bước 1 để người dùng nhập password