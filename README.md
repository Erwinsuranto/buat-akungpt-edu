# 1
```
(async () => {
  const s = await (
    await fetch("https://chatgpt.com/api/auth/session", {
      credentials: "include"
    })
  ).json();

  if (!s.accessToken) {
    console.error("No token!");
    return;
  }

  console.log("Token OK! Sending invite request...");

  const r = await fetch(
    "https://chatgpt.com/backend-api/accounts/ff598c4d-ccaf-40c1-bfaa-cb94565764b1/invites/request",
    {
      method: "POST",
      headers: {
        "authorization": `Bearer ${s.accessToken}`,
        "content-type": "application/json"
      },
      credentials: "include"
    }
  );

  const d = await r.json();

  console.log(
    r.status === 200 ? "SUCCESS!" : "❌ " + r.status,
    d
  );

  if (r.status === 200) {
    console.log("Refresh halaman (Ctrl+F5) lalu cek profile!");
  }
})();

```
# 2
```
fetch('https://chatgpt.com/api/auth/session')
  .then(res => res.json())
  .then(session => {
    if (!session || !session.accessToken) {
      alert("You are not logged into ChatGPT or failed to fetch the session!");
      return;
    }
 
    // Extract data from the session
    const accountId = session.account?.id || '';
    const email = session.user?.email || '';
    const planType = session.account?.planType || 'free';
    const iat = Math.floor(Date.now() / 1000);
    const exp = session.expires ? Math.floor(new Date(session.expires).getTime() / 1000) : iat + (30 * 24 * 3600);
 
    // Build a Fake (Synthetic) id_token for Codex
    const jwtHeader = { alg: 'none', typ: 'JWT', cpa_synthetic: true };
    const jwtPayload = {
      iat, exp,
      "https://api.openai.com/auth": {
        chatgpt_account_id: accountId,
        chatgpt_plan_type: planType,
        chatgpt_user_id: session.user?.id || '',
        user_id: session.user?.id || ''
      },
      email
    };
 
    const base64UrlEncode = (obj) => {
      const str = JSON.stringify(obj);
      const base64 = btoa(unescape(encodeURIComponent(str)));
      return base64.replace(/=/g, '').replace(//g, '-').replace(/\//g, '_');
    };
 
    const syntheticIdToken = `${base64UrlEncode(jwtHeader)}.${base64UrlEncode(jwtPayload)}.synthetic`;
 
    // Build the final auth.json structure
    const authConfig = {
      auth_mode: "chatgpt",
      OPENAI_API_KEY: null,
      tokens: {
        id_token: syntheticIdToken,
        access_token: session.accessToken,
        refresh_token: session.sessionToken || "placeholder", // ChatGPT uses sessionToken here
        account_id: accountId
      },
      last_refresh: new Date().toISOString()
    };
 
    const jsonString = JSON.stringify(authConfig, null, 2);
 
    // Trigger the download of auth.json
    const blob = new Blob([jsonString], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'auth.json';
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
 
    console.log("✅ auth.json has been successfully generated and downloaded!");
  })
  .catch(err => console.error("❌ An error occurred:", err));
```
# 3
```
(async () => {
  const s = await (await fetch("https://chatgpt.com/api/auth/session", { credentials: "include" })).json();
  console.log(JSON.stringify({
    "accessToken": s.accessToken,
    "refreshToken": s.refreshToken || "not available",
    "idToken": s.idToken,
    "email": s.user?.email || "unknown"
  }, null, 2));
```
})();
