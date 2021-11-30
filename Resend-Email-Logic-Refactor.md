### 이메일 재인증 로직 리팩토링 한 이유

<br>


- 가독성이 떨어진다.
- 예외처리를 중복으로 확인하고 있다.
- 불필요한 값을 인수로 보내고 있다. 
- resent_email과 change_email의 네이밍이 변경이 필요해 보였다.

<br>

> 리팩토링 전 로직
 
```python
class VerifyEmailMixin():
  def send_verification_email(self,request, signup_form, resent_email,change_email, email):
    if signup_form.is_valid():
      if email == 'new':
        pass

      elif email == 'again':
        user = User.objects.filter(email = resent_email).first()
        another_user = User.objects.filter(email=change_email).first()
        if not user:
          context = context_infor(msg='회원가입부터 해주세요',error=True)
          return context

        if another_user and another_user != user:
          context = context_infor(msg='이미 회원가입된 이메일입니다. 다른 이메일을 입력해주세요', error=True)
          return context
        
        elif user and user.is_active == False:
          signup_data = self._build_resend_dto(signup_form)
          user = UserService.update(user,signup_data, resent_email)
          mail_title, message_data, mail_to = UserService.verify_email_user(request, user.pk, signup_form.email)
          send_email.delay(mail_title, message_data, mail_to) 

          context = context_infor(
            msg='이메일을 인증해 회원가입을 완료하세요!',
              error=False
              )
```

<br>

> 리팩토링 후 

- try ~ except를 사용해 if ~ elif문의 사용을 최소화했다
- 불필요한 값은 제거했다
- 중복되는 예외처리는 제거하고 필요한 예외처리를 추가해주었다
- 적절한 띄어쓰기로 가독성을 높였다

```python
class VerifyEmailMixin():
    def send_verify_email(self, request, dto:ResendDto, signup_form, email):
        try:
            if signup_form.is_valid():
                if email == 'new':
                   pass 

                elif email == 'again':      
                    user = User.objects.get(email=dto.email)
                    resend_email_user = User.objects.get(email=dto.resend_email)
                    
                    if user != resend_email_user:
                        context = context_infor(msg='이메일을 확인해주세요 !', error=True)
                        
                        return context

                    if user.is_active == False:
                        user = UserService.update(dto.email, dto.resend_email)
                        mail_title, message_data, mail_to = UserEmailVerifyService.verify_email_user(request, user.pk, dto.resend_email)
                        
                        send_email.delay(mail_title, message_data, mail_to)
                        
                        context = context_infor(msg='이메일을 인증해 회원가입을 완료하세요!', error=False)
                        
                        return context
                
        except User.DoesNotExist:
            context = context_infor(msg='회원가입부터 해주세요', error=True)
                        
            return context
```