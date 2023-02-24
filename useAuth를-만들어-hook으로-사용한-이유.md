### hook이 필요했던 이유

1. 컴포넌트마다 로그인 유무를 계산해서 변수로 사용하던 상황
2. 분리되어있는 코드들을 하나로 묶을 상황이 필요
3. 로그아웃, 로그인에 따라 상태를 하나로 관리하고 싶은 상황

### 작성 코드

```javascript
import { useEffect, useCallback } from "react";
import { useNavigate } from "react-router-dom";
import { useCookies } from "react-cookie";
import { useRecoilState } from "recoil";

import jwt_decode from "jwt-decode";

import { userInfo, DEFAULT_USERINFO } from "@recoil/user/atoms";
import { menuState, repoMenuState } from "@recoil/sidebar/atoms";
import http from "@api/http";
import { useToast } from "@hooks/useToast";

function useAuth() {
  const [cookie, setCookie, removeCookie] = useCookies(); // browser 쿠키 사용정보
  const [user, setUser] = useRecoilState(userInfo); // recoil 내 유저정보
  const [menu, setMenu] = useRecoilState(menuState); // recoil 내 메뉴 정보
  const [repoMenu, setRepoMenu] = useRecoilState(repoMenuState); // recoil 내 레포지토리 메뉴 정보

  const navigate = useNavigate();
  const { setToast } = useToast();

  const deleteAccount = useCallback(async (email, password) => { // 계정삭제 시 동작할 코드
    http
      .post("member/delete", {
        email,
        password,
      })
      .then(({ data }) => {
        if (data) {
          setUser(DEFAULT_USERINFO);
          setToast({ message: "회원 탈퇴 성공!" });
          setToast({ message: "메인 페이지로 이동합니다." });
          _removeToken();
          _goHome();
        }
      })
      .catch(() => {
        setToast({
          message: "내부문제로 삭제되지 않았습니다. 다음에 다시 시도해주세요.",
        });
      });
  }, []);

  const logout = useCallback(() => { // 로그아웃 상황
    _logout();
    _removeToken();
    setUser(DEFAULT_USERINFO);
    setToast({ message: "로그아웃 성공!" });
    _goHome();
  }, []);

  const login = useCallback( // 로그인
    (_token) => {
      const token = cookie.accessToken || _token;
      // console.debug("@login", token);
      if (token) {
        const decodeAccessTokenUserInfo = jwt_decode(token);
        _getUserInfo(({ data }) => {
          setUser((prev) => ({
            ...prev,
            id: data.id,
            nickname: data.nickname,
            email: data.email || decodeAccessTokenUserInfo.email,
            img_url: data.avataUrl,
            role: data.role,
            githubSync: data.githubSync,
            githubId: data.githubId,
            logined: true,
          }));
          setToast({ message: "로그인 성공!" });
          _goHome();
        });
      }
    },
    [cookie.accessToken]
  );

  useEffect(() => { // cookie에서 accessToken, refreshToken을 확인해 만료시, 새로 로그인 
    if (cookie.accessToken && cookie.refreshToken) {
      const decodeAccessTokenUserInfo = jwt_decode(cookie.accessToken);
      const decodeRefreshTokenUserInfo = jwt_decode(cookie.refreshToken);

      if (!_isExpiredToken(decodeAccessTokenUserInfo.exp)) {
        _getUserInfo(({ data }) => {
          setUser((prev) => ({
            ...prev,
            id: data.id,
            nickname: data.nickname,
            email: data.email || decodeAccessTokenUserInfo.email,
            img_url: data.avataUrl,
            role: data.role,
            githubSync: data.githubSync,
            githubId: data.githubId,
            logined: true,
          }));
        });
      } else if (
        _isExpiredToken(decodeAccessTokenUserInfo.exp) &&
        _isExpiredToken(decodeRefreshTokenUserInfo.exp)
      ) {
        _removeToken();
        // 둘 다 만료가 됐으면 로그아웃 시키기
        setUser(DEFAULT_USERINFO);
        setToast({ message: "인증이 만료되었습니다. 다시 로그인 해주세요!" });
        navigate("/signin");
      }
    }
  }, [cookie.accessToken, cookie.refreshToken]);

  const _checkLogin = useCallback(() => { // 로그인 정보 가져오기
    if (cookie.accessToken) {
      const decodeAccessTokenUserInfo = jwt_decode(cookie.accessToken);
      if (!_isExpiredToken(decodeAccessTokenUserInfo.exp)) {
        _getUserInfo(({ data }) => {
          setUser((prev) => ({
            ...prev,
            id: data.id,
            nickname: data.nickname,
            email: data.email || decodeAccessTokenUserInfo.email,
            img_url: data.avataUrl,
            role: data.role,
            githubSync: data.githubSync,
            githubId: data.githubId,
            logined: true,
          }));
        });
      }
    }
  }, [cookie.accessToken]);

  const _isExpiredToken = (exp) => {
    return exp * 1000 < Date.now();
  };

  const _removeToken = useCallback(() => {
    removeCookie("accessToken", { path: "/" });
    removeCookie("refreshToken", { path: "/" });
    removeCookie("type", { path: "/" });
  }, []);

  const _goHome = useCallback(() => {
    setMenu("dashboard");
    setRepoMenu("myrepo");
    navigate("/");
  }, []);

  const _logout = useCallback(() => {
    http.post("auth/logout");
  }, []);

  const _getUserInfo = useCallback((callback = () => {}) => {
    http
      .get(`member`)
      .then(callback)
      .catch((e) => {
        console.error("[useAuth ERROR]", e);
      });
  }, []);

  return {
    logout,
    login,
    deleteAccount,
    hasAuth: user.logined,
    auth: user,
  };
}

export default useAuth;
```