```haskell

-- questions
-- 1. auto generate state if it's missing?
-- 2. shall verify access token response header
--     Cache-Control: no-store
--     Pragma: no-cache
-- 3. maybe an AuthFlow data type which would 
--    determine response type and grant type

data ResponseType = Code | Token (maybe not support) | ...
newtype State = ...
newtype AuthorizationCode = ...
type Scope = [Text]

data AuthorizationCodeRequest = AuthorizationCodeReq 
{ responseType :: ResponseType
, clientId :: Text
, redirectUri :: Maybe Text
, scope :: Scope
, state :: Maybe State
}

data AuthorizationCodeResponse = AuthorizationCodeResponse
{ code :: AuthorizationCode
, state :: Maybe state
}

data AuthorizationCodeErrorCode = invalid_request | unauthorized_client | ...

data AuthorizationCodeErrorResponse = AuthorizationCodeErrorResponse
{ error :: AuthorizationCodeErrorCode
, errorDescription :: Maybe Text
, errorUri :: Maybe URI
, state :: Maybe State
}

data GrantType = authorization_code | password | refresh_token

data AccessTokenRequest = AccessTokenRequest 
{ grantType :: GrantType
, code :: AuthorizationCode
, redirectUri :: URI
, clientId :: Text
}

data AccessTokenResponse = AccessTokenResponse
{ accessToken :: AccessToken
, tokenType :: Text?
, expiresIn :: Number
, refreshToken :: RefreshToken
, example_parameter :: ????
}

data AccessTokenErrorResponeErrorCode = invalid_request | invalid_client | ...

data AccessTokenErrorResponse = AccessTokenErrorResponse
{ error :: AccessTokenErrorResponeErrorCode
, errorDescription :: Maybe Text
, errorUri :: Maybe URI
}

data RefreshTokenRequest = RefreshTokenRequest
{ grantType :: GrantType 
, refreshToken :: RefreshToken
, scope :: Scope
}


```