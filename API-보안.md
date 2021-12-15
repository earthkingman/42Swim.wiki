### Session   Cookie 방식 대신 JWT을 선택한 이유
- Session / Cookie 방식
  - 세션은 클라이언트 별로 사용자 정보를 서버에 저장
  - http의 stateless 한 성격을 stateful 하게함

- JWT(Json Web Token)
  - 토큰 기반 인증 방식으로, 필요한 정보를 토큰 body에 저장해 클라이언트가 가지고 있고 그것을 증명서처럼 사용
  - stateless 함

#### 결론 : 우리 서비스는 로그인 과정을 passport 모듈을 사용하고 있다. 그래서 세션관리가 쉬움. 하지만 REST Architecture의 원칙 Stateless를 지켜야 한다고 생각했고, JWT를 사용하기로 정함.

### Acess Token과 Refresh Token을 사용한 이유
- Access Token만 사용하는 경우 인증 방식의 문제
  - 제 3자에게 토큰을 탈취당하게 되면, 토큰의 유효기간이 만료되기 전까지는 막을 방법이 없다고 생각했습니다.
  - 토큰을 탈취를 대비하여 유효기간을 짧게 설정한다면, 로그인 자주 해야한다는 단점이 사용자를 불편하게 만듭니다.
#### 해결 방안 : 긴 유효기간을 가지는 Refresh Token을 발급하여 Access Token이 만료되었을 때 새로 발급을 해줍니다.

***

### 개발

- AccessToken 발급

누구든지 토큰의 내용을 볼 수 있기 때문에 유출되어도 상관없고, 사용자를 구분할 수 있는 최소한의 정보만을 payload에 담았습니다.
```ts
 public accessSign(user): Promise<any> {
        const payload = {
            id: user.id,
        };
        return jwt.sign(payload, this.secret, {
            expiresIn: "5m",
        });
    }
```
- AccessToken 검증

```ts
    public accessVerify(access_token: string) {
        let decoded = null;
        try {
            decoded = jwt.verify(access_token, this.secret);
            return {
                ok: true,
                id: decoded.id,
            };
        } catch (error) {
            return {
                ok: false,
                message: error.message,
            };
        }
    }
```

- refreshToken 발급 

refreshToken 만료 기간을 14일로 지정했습니다.

```ts 
    public refreshSign() {
        return jwt.sign({}, this.secret, {
            expiresIn: "14d",
        });
    }
```

- refreshToken 검증

클라이언트에서 받은 refreshToken과 데이터베이스에 저장된 refreshToken을 비교합니다. 동일한 경우에는 토큰키를 사용해 검증 로직을 진행하고 True or False 값을 리턴합니다.

```ts
  public async refreshVerify(refresh_token, userId) {
        const userService = new UserService();
        const exUser = await userService.findUserById(userId);
        try {
            if (refresh_token === exUser.token) {
                try {
                    jwt.verify(refresh_token, this.secret);
                    return true;
                } catch (err) {
                    console.log(err.message);
                    return false;
                }
            } else {
                return false;
            }
        } catch (error) {
            console.log(error.message);
            return false;
        }
    }
```