### 비밀번호 찾기 리팩토링 한 이유

<br>

각각의 view의 가독성이 좋지 않아 로직의 흐름을 읽기 힘들었다. 

```python
class FindPasswordEmailView(View):
    '''
    description: 비밀번호 찾으려는 유저의 이메일 유효성 검증, 검증 후 인증번호 이메일로 발송
    '''
    def post(self, request, *args, **kwargs):
        if request.is_ajax():
            data = self._build_vaild_email(request)
            result = UserService.vaildate_user_email(data)

            if result['error']:
                return JsonResponse(result)

            auth_num = email_auth_num()

            result['user'].auth = auth_num
            result['user'].save()

            context = UserEmailVerifyService.send_email_with_auth_num(data.email, auth_num)

            return JsonResponse(context)

    def _build_vaild_email(self, request):
        data = json.loads(request.body)

        return VaildEmailDto(
            email = data.get('email')
        )
```

```python
class AuthNumConfirmView(View):
    '''
    description: 인증번호 유효성 검증, 검증 후 비밀번호 변경 view로 이동
    '''
    def get(self, request, *args, **kwargs):
        context = context_info(name=request.user.nickname)

        return render(request,'change-password.html',context)

    def post(self, request, *args, **kwargs):
        if request.is_ajax():
            data = self._build_user_confirm_info(request)
            result = UserEmailVerifyService.verify_num(data)

            if not result['success']:
                return JsonResponse(result)

            user = UserService.get_filter_auth_user(data)

            user.auth = ''
            user.save()

            request.session['auth'] = user.email
            context = context_info(result=user.email, success=True) 

            return JsonResponse(context)

    def _build_user_confirm_info(self, request):
        data = json.loads(request.body)

        return UserConfirmDto(
            email=data.get('email'),
            valid_num=data.get('valid_num')
        )
```
```python
@method_decorator(csrf_exempt, name='dispatch') 
class ValidChangePwdView(View):
    '''
    description: 변경된 비밀번호 유효성 검증, 검증후 유저의 비밀번호 변경
    '''
    def get(self, request, *args, **kwargs):
        reset_pwd_form = ChangeSetPwdForm(None)
        context = context_info(forms=reset_pwd_form)

        return render(request, 'valid-change-pwd.html', context)

    def post(self, request, *args, **kwargs):
        if request.is_ajax():
            data = self._build_vaild_pwd_info(request)
            current_user = UserService.get_email_user(data.auth)
            
            auth_login(request, current_user)

            reset_pwd_form = ChangeSetPwdForm(current_user, json.loads(request.body))
            result = UserEmailVerifyService.verify_change_pwd(reset_pwd_form, current_user)
            
            return JsonResponse(result)

    def _build_vaild_pwd_info(self, request):
        return AuthDto(
            auth = request.session.get('auth'),
            user = request.user
        )
```