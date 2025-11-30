# owasp_juice_shop
basics of owasp juice Shop






TASK 1 — LOGIN BRUTE FORCE:-
(TryHackMe Juice Shop – Broken Authentication Project)
________________________________________
1. Vulnerability Description:-
Brute Force Attack ek aisa attack hota hai jisme attacker repeatedly multiple username–password combinations try karta hai until successful login mil jaye.
Agar application me:
•	rate limiting nahi ho
•	weak passwords allow ho
•	account lockout nahi ho
•	error responses consistent ho
to attacker easy tarike se user ya admin account hijack kar sakta hai.
Juice Shop brute-force ke liye vulnerable hai because:
•	Login endpoint (/rest/user/login) fail attempts par koi blocking nahi karta
•	Error response length predictable hota hai
•	Server rate limit nahi lagata
•	Brute-forcing tools like Burp Intruder easy work karte hain
________________________________________
2. Tools Used:-
✔ Burp Suite Community Edition:
•	Proxy → Request intercept
•	Intruder → Payload injection
•	Compare response status & length
✔ SecLists Wordlist:
•	Common passwords used to brute force account
✔ Firefox Browser:
•	Login page access
________________________________________
3. Exploitation Steps:-
________________________________________
STEP 1 — Login Page Open Karna:-
 

Explanation:
Yaha main Juice Shop ka login page open karta hoon jahan username aur password fields clearly visible hain.
Ye brute-force attack ka starting point hota hai.
________________________________________
STEP 2 — Wrong Credentials Enter Karke Request Capture:-
 
 
Explanation:
Yaha main intentionally galat credentials enter karta hoon jisse login request Burp Suite me capture ho sake.
Isse hume samajh aata hai ki request ka structure kya hai:
•	POST request
•	/rest/user/login endpoint
•	JSON body with "email" & "password"
________________________________________
STEP 3 — Burp Proxy Me Request Intercept:-
 
Explanation:
Burp Suite Proxy ON karne ke baad login request capture hoti hai.
Yahin se brute-force attack ka payload inject kiya jaayega.
________________________________________
STEP 4 — Request Ko Intruder Me Send Karna:-
 
Explanation:
Burp me “Send to Intruder” click karke:
•	“Positions” tab me username & password fields select kiye
•	Ye brute-force ke targets hote hain
Ye selection batata hai ki Intruder kis jagah payload try karega.
________________________________________
STEP 5 — Payload Wordlist Add Karna (Password List):-
 Explanation:
Yaha main SecLists → Common Credentials wali password list load karta hoon.
Is list me common passwords hote hain jisse admin password guess hone ka chance high hota hai.
________________________________________
STEP 6 — Intruder Attack Start Karna:-
 Explanation:
Intruder attack launch hone ke baad:
•	Multiple login attempts send hote hain
•	Har request ka status code, response length check hota hai
•	Galat password = 401
•	Sahi password = 200 OR response size different
Yaha different response length se valid credentials identify huye.
________________________________________
STEP 7 — Successful Login (Proof of Brute Force Success):-
 Explanation:
Brute force se milne wale correct password se login successful hua:
•	“Welcome Back!” notification aaya
•	Account dashboard open ho gaya
•	Ye brute-force vulnerability ka final proof hai
________________________________________
4. Impact:-
Brute-force vulnerability ka impact:
•	Admin account compromise
•	Sensitive information leakage
•	Full control of application
•	Customer data exposed
•	Fraud & impersonation risk
•	Session hijacking possible
Juice Shop me attacker admin@juice-sh.op ka password crack karke complete access le sakta hai.
________________________________________
5. Mitigation Strategies:-
✔ Strong password policy enforce karo-
•	Minimum 12 characters
•	Special symbols
•	Upper-lower mix
✔ Account lockout implement karo-
•	5 wrong attempts → lock for 15–30 min
✔ Rate limiting-
•	Per IP throttling
•	Request frequency monitor
✔ CAPTCHA on login-
•	Automated bots prevent hote hain
✔ Generic error messages-
•	“Invalid credentials”
•	Server password difference leak na kare
✔ MFA (Multi-Factor Authentication)-
•	Login brute-force hone ke baad bhi entry block ho jati hai














TASK 2 — SESSION FIXATION & SESSION HIJACKING
(TryHackMe Juice Shop – Broken Authentication Project)
________________________________________
1. Vulnerability Description:-
Session Fixation / Session Hijacking tab hota hai jab attacker kisi user ka authentication session:
•	capture,
•	reuse,
•	ya manipulate kar leta hai
aur bina password ke unauthorized access mil jata hai.
Juice Shop JWT (JSON Web Token) based sessions use karta hai, jisme:
•	Token easily intercept ho sakta hai
•	Expiry weak hoti hai
•	Validation strict nahi hota
•	Token replay attack possible hota hai
Yeh ek Broken Authentication ka major form hai.
________________________________________
2. Tools Used:-
✔ Burp Suite Proxy1:
•	Session cookie capture karne ke liye
•	Token replay test
•	Request header modification
✔ Firefox Developer Tools:
•	Cookies tab
•	LocalStorage/sessionStorage view
✔ curl (optional):
•	Token reuse testing ke liye
________________________________________
3. Exploitation Steps :-
Below steps are exactly matched with your uploaded images.
________________________________________
STEP 1 — Login Session Generate Karna:-
 
 Explanation:
Yaha user normal login karta hai. Successful login ke baad browser me JWT session token create hota hai.
Is token ko hijack karna hamara objective hai.
________________________________________
STEP 2 — Burp Suite Me Token Intercept Karna:-
 
Explanation:
Burp Proxy ON karne ke baad /rest/user/whoami aur login request intercept hoti hai.
Yaha hume JWT token milta hai jo kuch iss tarah hota hai:
Yahi session hijacking ka starting point hai.
________________________________________
STEP 3 — Session Information (whoami) Capture Karna:-
 
Explanation:
Is request me:
•	Token user ka email identify karta hai
•	/whoami endpoint se proof milta hai ki token valid hai
Is token ko reuse karke dusra attacker user ka session le sakta hai.
________________________________________
STEP 4 — Session Token Replay Attack:-
 
 
Explanation:
Attacker same captured token ko Burp Repeater, curl, ya browser me set karke request bhejta hai.
Server bina password firse verify kiye session accept kar leta hai.
This confirms Session Hijacking successful.
________________________________________
STEP 5 — Final Proof: Admin Panel / Privileged Access:-
 
Explanation:
Captured token ko reuse karke:
•	Admin panel access ho gaya
•	Restricted data visible ho gaya
•	Attack successful
Ye brute-force ke bina pure session hijack se login ka proof hai.
________________________________________
4. Impact:-
✔ Account takeover
Attacker kisi bhi user ka session chura sakta hai.
✔ Privilege escalation
User → Admin access possible.
✔ Sensitive data exposure
Orders, emails, user data, basket IDs accessible.
✔ Full application compromise
Token hijack hone se entire site attacker ke control me aa sakti hai.
________________________________________
5. Mitigation Strategies
🔐 Secure Session Management-
•	JWT expiry short rakho (5–10 min)
•	Force re-login after sensitive actions
🔄 Regenerate session on login-
•	Same session token wapis use na ho
🚫 Disable token replay-
•	Token reuse detection lagao
•	IP + user-agent based checks
🔑 HttpOnly + Secure Cookie Flag-
•	Client-side JS se token steal nahi ho sakta
🛡 Signature validation-
•	Compromised token reject karo
🔐 Multi-Factor Authentication-
•	Hijacked token ka access useless ho jata hai











TASK 3 — Broken Authorization via Cookie 
(OWASP Juice Shop – TryHackMe Project)
________________________________________
1. Vulnerability Name:-
Broken Authorization via Cookie / Weak Access Control / Privilege Escalation
________________________________________
2. Vulnerability Description:-
Broken Authorization ek aisi vulnerability hai jisme application
authorization decisions client-side data jaise cookies, JWT tokens, URL IDs, ya JavaScript routes par dependent hoti hai.
Agar user ka role, permissions ya admin access client-side se control ho jata hai
to attacker:
•	Cookies modify karke
•	JWT tamper karke
•	Authorization headers edit karke
•	URL access manipulate karke
admin access ya elevated privileges le sakta hai.
OWASP Juice Shop me:
•	Admin panel ka route (/#/administration) client-side JavaScript me exposed hai.
•	JWT token me user information stored hoti hai.
•	Server proper authorization validation nahi karta.
•	Burp Suite se request modify karne par admin access mil jata hai.
Ye saari cheeze Broken Access Control vulnerability ka clear proof hai.
________________________________________
3. Impact (Why This Is Dangerous?):-
If authorization is broken:
•	❌ Attacker admin panel access kar sakta hai
•	❌ Users list, feedback, orders, internal data dekh sakta hai
•	❌ Sensitive operations perform kar sakta hai (delete feedback, manage items)
•	❌ Full application compromise possible
This is a critical severity vulnerability (CVSS 8.5+).
________________________________________
4. Tools Used:-
✔ Burp Suite
For intercepting & modifying authorization tokens.
✔ Firefox Developer Tools
For client-side JS route discovery.
✔ Browser Cookies / JWT Viewer
To identify token-based authorization.
________________________________________
5. Exploitation Steps :-
Below are the exact steps you performed.
I have marked where to insert each screenshot.
________________________________________
Step 1 – Inspect Client-Side JavaScript to Discover Admin Route:
Attacker ne Firefox DevTools → Sources panel open kiya
aur main.js aur 705.js files ko search kiya.
Yaha “admin” keyword mil gaya:
path: 'administration'
component: cr
➡️ Ye confirm karta hai ki admin panel ka route exists karta hai client-side me
aur application isse hide nahi karti.
   
    
________________________________________
Step 2 – Attempt Direct Access to Admin Panel:
Attacker ne browser me URL manually access kiya:
http://<IP>/#/administration
Isse pata chala:
•	Page exist karta hai
•	Authorization check properly enforced nahi ho raha
  ________________________________________

Step 3 – Privilege Escalation Successful (Admin Access):
After modifying the request, attacker successfully reached:
➡️ Admin Dashboard
which contains:
•	Registered Users list
•	Customer Feedback
•	Admin operations (delete feedback)
   ________________________________________
6. Root Cause Analysis:-
1.	Admin route exposed in front-end JS
2.	No server-side authentication enforcement
3.	JWT/cookie modification not validated
4.	Direct URL access allowed without proper checks
5.	Authorization relies on client-side values
________________________________________
7. Mitigation Strategies:-
✔ Implement Strong Server-Side Authorization-
Har request par backend ko:
•	User role
•	Session validity
•	Token integrity
verify karna chahiye.
✔ Hide Sensitive Routes-
Admin routes should never be visible in client-side JS.
✔ Use Signed & Encrypted JWT-
So attacker cannot tamper with claims.
✔ Short Token Expiry-
Expired tokens must be rejected.
✔ Role-Based Access Control (RBAC)-
Admin pages server-side roles se hi access hon.
✔ Validate All Direct URL Requests-
If role != admin, return HTTP 401.
________________________________________
8. Final Conclusion:-
Tumne successfully prove kiya:
✔ Admin route client-side exposed tha
✔ Authorization weak thi
✔ Token/cookie tampering possible thi
✔ Direct admin access mil gaya
✔ Admin panel operations perform ho sakte the





Task 4 – Weak Password Reset Logic: 
________________________________________
Objective:-
Check karna ki Juice Shop ka "Forgot Password" system secure hai ya nahi —
kya attacker kisi user ka password bina permission reset kar sakta hai?
________________________________________
1. Vulnerability Description:-
OWASP Juice Shop ka password reset system bahut weak hai because:
•	Security question ko guess karna easy hota hai
•	Reset ke liye koi email token / OTP nahi milta
•	Email verify nahi hoti
•	Rate-limiting nahi hai
•	Security answer ko user ko hi dikhaya jata hai (big flaw)
Iska matlab: Attacker sirf security question guess karke kisi bhi user ka password reset kar sakta hai.
________________________________________
 2. Exploit Steps :-
________________________________________
Step 1 – Forgot Password Page Open Karna:
  Explanation:
Yaha attacker “Forgot Password” page open karta hai.
Ab wo victim ka email enter karega taaki check ho sake ki account exist karta hai ya nahi.
________________________________________
Step 2 – Victim Email Enter Karna:
  Explanation :
Jab attacker jim@juice-sh.op type karta hai, system uska security question reveal kar deta hai:
“Your eldest sibling’s middle name?”
Google krne par eldest sibling’s middle name- “Samuel” aata hai.
Ye bahut bada flaw hai, kyunki attacker ko pata chal jata hai ki question kya hai.
Ab wo guess karke answer try kar sakta hai.
________________________________________
Step 3 – Security Question Guess Karna:
  Explanation :
Attacker ne guess attempt kiya — aur system ne usse password reset page par allow kar diya.
Yaha koi OTP, email verification, ya reset link nahi aata.
Direct new password set ho jata hai → very weak logic.
________________________________________
Step 4 – New Password Set Karna:
  Explanation:
Ab attacker directly victim ka password set kar raha hai.
System ko koi farq nahi padta ki request real user kar raha hai ya attacker.
________________________________________
Step 5 – Password Successfully Reset Ho Gaya:
 
Explanation:
Ye confirmation dikhata hai ki attacker ne successfully Jim ka account reset kar diya.
Ab attacker Jim ke account me login kar sakta hai using the new password.
________________________________________
 3. Impact:-
Attacker kisi bhi user ka password reset karke account le sakta hai
•	Admin accounts bhi takeover ho sakte hain
•	Sensitive data compromise ho jata hai
•	Full account hijacking possible hai
________________________________________
 4. Mitigation:-
✔ Security questions ko completely remove karo
✔ Reset process me email OTP / token-based reset use karo
✔ Rate limiting enable karo
✔ Security questions ko UI par reveal mat karo
✔ Reset request me CAPTCHA lagao
✔ 2FA (Two-Factor Authentication) add karo
________________________________________
Conclusion:-
“Password reset system weak tha kyunki email OTP nahi tha aur security question guess ho sakta tha.
Attacker ne sirf question guess karke Jim ka password reset kar diya — pura account hijack ho gaya.”













Task 5: Basic HTTP Authentication Attack
(Using DVWA Screenshot)
________________________________________
1. Vulnerability Overview:-
Basic HTTP Authentication ek simple username–password based access control mechanism hota hai jisme web server protected resource ko access karne se pehle client se credentials maangta hai.
Agar credentials sahi nahi hote ya user unauthorized hota hai – server 403 Forbidden ya 401 Unauthorized return karta hai.
Ye protection mostly admin pages, monitoring routes, aur sensitive system endpoints me lagaya jata hai.
________________________________________
2. Objective of the Task:-
Is task ka main goal tha:
•	Kisi aise endpoint ko access karna jo BasicAuth ya access control se protected ho
•	Unauthorized request bhejna
•	Server ka response capture karna
•	Prove karna ki resource Basic HTTP Authentication se protected hai
•	Attack simulation explain karna
________________________________________
3. Target Page Attempted:-
DVWA web server me humne sensitive admin/monitoring page ko access karne ki koshish ki:
http://10.49.134.232/server-status
Ye page normally Apache server ka mod_status endpoint hota hai jisme server load, uptime, processes jaisi information hoti hai — jo publicly accessible nahi honi chahiye.
________________________________________
4. Attack Execution Steps :-
Step 1 — Browser me URL enter kiya:
Attacker ne unauthorized request bheji:
http://10.49.134.232/server-status
Step 2 — Server ne Unauthorized Request ko Reject kar diya:
Server ne turant 403 Forbidden return kiya.
Ye proof hai ki endpoint restricted access me hai, jise sirf valid authenticated users hi access kar sakte hain.
Step 3 — Behavior Analysis:
403 ka matlab:
•	Either “BasicAuth required”
•	Or “Access denied to non-local users”
•	Apache server ne external IP ko reject kar diya
•	Unauthorized attacker ko access nahi diya
________________________________________
5. Screenshot Evidence:-
 
Screenshot Explanation 
•	Is screenshot me clearly dikh raha hai ki /server-status page protected hai.
•	Server ne unauthorized request ko reject karke 403 Forbidden diya.
•	Neeche Apache/2.4.7 (Ubuntu) ka banner bhi visible hai.
•	Ye BasicAuth/Access-Control protection ka live evidence hai.
Is screenshot se confirm hota hai ki sensitive endpoint anonymous/public attacker ke liye locked hai.
________________________________________
6. Root Cause:-
Possible misconfigurations / security mechanisms:
•	Apache configuration me Require local enabled
•	Ya BasicAuth enabled but no credentials provided
•	Server non-local connections ko deny karta hai
•	Proper authentication required hai resource access ke liye
Example config:
<Location /server-status>
    SetHandler server-status
    Require local
    # OR
    AuthType Basic
    AuthUserFile /etc/apache2/.htpasswd
    Require valid-user
</Location>
________________________________________
7. Impact (If Misconfigured):-
Agar BasicAuth misconfigured hota, to attacker:
•	Server info dekh sakta
•	Running processes padh sakta
•	Apache version, modules aur load jaan sakta
•	Attack planning (LFI, RCE, exploit selection) aasaan ho jati
Fortunately, DVWA server me page protected hai.
________________________________________
8. Mitigation (Fixes):-
✔ Sensitive routes pe BasicAuth enable rakho
✔ IP-based restriction enforce karna (Require local)
✔ .htpasswd strong password rakhna
✔ Server-status ko public access se hamesha hide karo
✔ Apache Hardening:
ServerSignature Off  
ServerTokens Prod
✔ Firewall se external access block karna
________________________________________
9. Conclusion:-
Task 5 successfully complete hua — attacker ne restricted endpoint access karne ki koshish ki aur server ne 403 Forbidden dekar unauthorized access block kar diya.
DVWA screenshot ne clearly prove kar diya ki Basic HTTP Authentication / Access Control working and effective hai.


NOTE:- “Juice Shop me BasicAuth route by-default nahi hota, isliye BasicAuth demonstration DVWA environment me perform kiya.”


