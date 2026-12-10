
ARGOUS corporation

sample incident

دارایی های سازمان یک وب سرور هست که باید بررسی داشته باشیم و پشت فایروال پنهان شدن 
ویکک برنامه تحت وب رای کارمندان سازمان 

سناریو 
۹
تماس تلفهنی از سامانه 
مدیر مشتریان
سرور سی ار ام 
tcp port 4444 در حالت لیسین

گزارش به تیم امنیت
# Reconnaissance 

به دلیل فعالیت های زیادی که در فعالیت داده بوده شناسایی شده

Thread acters 

have two
باید threat intel باشه تا آی پی های وارد شده رو بررسی بکنند و این های رو نداشتن

have 3 mistakes ; 
1.  ignored firewall alerts of pre attack traffics
2.  No Threat intel about known malicious IP

# Scan and Exploit  Web App

3.  failed  to fixed known server side request frogery  SSRF  and command injection vulneribilities.

شما سرور رو مجبور به فرایند خاصی میکنید ، به اون SSRF میگویند ، 
شما میتونید دستور هایی که مربوط به OS هست رو بتونید اجرا بکنید 


# Pivot and Internal Scanning 

1. Dual-Homed host allowed pivot around the firewall 
2.  no monitoring on the internal network

چون هیچ محدودیتی روی سرور نبوده پس تونستن راحت وارد شوند


# Lateral Movement

یک اسکن در زمانی که در خارج از سازمان انجام میشه و میتونی بببنی که چه داره اون سازمان 
حالا اومدن

1. esily cracked password
2.  Password reuse From CRM  to domain

# Domain Password Access and Pivoting

1.  Asset mgt. account had  same password on all systems
2.  No alerts for  new software on critical systems

# Establishing Presistence , command & control

1. Did't  add filters for IP addresses
2. Did't  scan rest  of network of  indicators of compromise
IOC / IOD / IOA / IOE

یک فرایند Incident در یک شرکت از دید خود اتکر و خود سازمان

Incident Handeling

====================================
قسمت دوم

Incident Handeling

Incident Response

یک برنامه ای در جهت جلو /یری از نفوذ سرقت دیتا  ، برای رخ داد های مختلف برای سازمان ما کار بکنه 

![[Pasted image 20261208140219.png]]


پلن ریخت خیلی مهمه و باید قبل از حادثه ریخته بشه 
بخش مهمی از قابلیت های سازمان ها 

![[Pasted image 20261208140540.png]]



ایوونت یک داده ای هست که قابلیت اندازه گیری دارد


![[Pasted image 20261208140732.png]]


هر اکشن در سیستم یا نتورک یک ایوونت هست

incident یک اووینت با پیامد منفی

تلاش یک مهاجم برای نفوذ به سرور ما یک incident حساب میشه و اگر بیاد و اکسپلویت  بکنه اون هم incident 

![[Pasted image 20261208141104.png]]


incident handeling 
تعریف واضح از پ
![[Pasted image 20261208141230.png]]گ

باید دامنه را خیلی از دامنه نفوذ بالا تر ببریم

نسب به قوانین همیشه آگاه باشیم

![[Pasted image 20261208141712.png]]


یکی از دلایل واحد امنیت برای حفظ کسب و کار سازمان هستت 

![[Pasted image 20261208142620.png]]

![[Pasted image 20261208142834.png]]![[Pasted image 20261208142939.png]]![[Pasted image 20261208153233.png]]


![[Pasted image 20261208153432.png]].


![[Pasted image 20261208153657.png]]![[Pasted image 20261208153923.png]]![[Pasted image 20261208154050.png]]

هدف ما درک life cycle اتکر ها بوده

در کل قسمت سوم از فصل یک در مورد Cyber kill Chain بود



قسمت ۴ 
یکی از مهم ترین موارد Preparation هست 

![[Pasted image 20261208162929.png]]![[Pasted image 20261208163254.png]]

او اس سیفت برای دفاع گر ها استفاده میشود

جامپ بک : برای اینکه عمل کرد بهتری داشته باشد 

بررسی Endpoint  Hardening
 که استاد در قسمت ۴ در فصل اول میگوید
 what is PAM ?!
![[Pasted image 20261208164152.png]]


![[Pasted image 20261208170408.png]]

stack trace چی هست ؟!

![[Pasted image 20261208175930.png]]![[Pasted image 20261208180049.png]]

به عنوان کارشناس IR باید initial investigation بکنیم![[Pasted image 20261208180420.png]]

![[Pasted image 20261208181031.png]]![[Pasted image 20261208181326.png]]

Rootkit چی هست؟!![[Pasted image 20261208181545.png]]

![[Pasted image 20261208181822.png]]

![[Pasted image 20261208182207.png]]![[Pasted image 20261208182447.png]]