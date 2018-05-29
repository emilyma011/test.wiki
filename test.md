1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51
52
53
54
55
56
57
58
59
60
61
62
63
64
65
66
67
68
69
70
71
72
73
74
75
76
77
78
79
80
81
82
83
84
85
86
87
88
89
90
91
92
93
94
95
96
97
98
99
100
101
102
103
104
105
106
107
108
109
110
111
112
113
114
115
116
117
118
119
120
121
122
123
124
125
126
127
128
129
130
131
132
133
134
135
136
137
138
139
140
141
142
143
144
145
146
147
148
149
150
151
152
153
154
155
156
157
158
159
160
161
162
163
164
165
166
167
168
169
170
171
172
173
174
175
176
177
178
179
180
181
182
183
184
185
186
187
188
189
190
191
192
193
194
195
<!-- HTML for static distribution bundle build -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>XDAEX API</title>
  <link rel="stylesheet" type="text/css" href="webjars/springfox-swagger-ui/springfox.css?v=2.8.0-SNAPSHOT" >
  <link rel="stylesheet" type="text/css" href="webjars/springfox-swagger-ui/swagger-ui.css?v=2.8.0-SNAPSHOT" >
  <link rel="stylesheet" type="text/css" href="webjars/springfox-swagger-ui/footer.css?v=2.8.0-SNAPSHOT" >
  <style>
    html
    {
      box-sizing: border-box;
    }
    *,
    *:before,
    *:after
    {
      box-sizing: inherit;
    }

    body {
      margin:0;
      background: #fafafa;
    }
    /*added by john 2-22*/
    .insertDom h4{
      border-bottom: 1px solid rgb(230, 182, 182);
      padding: 5px 0;
    }
  </style>
</head>

<body>

<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" style="position:absolute;width:0;height:0">
  <defs>
    <symbol viewBox="0 0 20 20" id="unlocked">
      <path d="M15.8 8H14V5.6C14 2.703 12.665 1 10 1 7.334 1 6 2.703 6 5.6V6h2v-.801C8 3.754 8.797 3 10 3c1.203 0 2 .754 2 2.199V8H4c-.553 0-1 .646-1 1.199V17c0 .549.428 1.139.951 1.307l1.197.387C5.672 18.861 6.55 19 7.1 19h5.8c.549 0 1.428-.139 1.951-.307l1.196-.387c.524-.167.953-.757.953-1.306V9.199C17 8.646 16.352 8 15.8 8z"></path>
    </symbol>

    <symbol viewBox="0 0 20 20" id="locked">
      <path d="M15.8 8H14V5.6C14 2.703 12.665 1 10 1 7.334 1 6 2.703 6 5.6V8H4c-.553 0-1 .646-1 1.199V17c0 .549.428 1.139.951 1.307l1.197.387C5.672 18.861 6.55 19 7.1 19h5.8c.549 0 1.428-.139 1.951-.307l1.196-.387c.524-.167.953-.757.953-1.306V9.199C17 8.646 16.352 8 15.8 8zM12 8H8V5.199C8 3.754 8.797 3 10 3c1.203 0 2 .754 2 2.199V8z"/>
    </symbol>

    <symbol viewBox="0 0 20 20" id="close">
      <path d="M14.348 14.849c-.469.469-1.229.469-1.697 0L10 11.819l-2.651 3.029c-.469.469-1.229.469-1.697 0-.469-.469-.469-1.229 0-1.697l2.758-3.15-2.759-3.152c-.469-.469-.469-1.228 0-1.697.469-.469 1.228-.469 1.697 0L10 8.183l2.651-3.031c.469-.469 1.228-.469 1.697 0 .469.469.469 1.229 0 1.697l-2.758 3.152 2.758 3.15c.469.469.469 1.229 0 1.698z"/>
    </symbol>

    <symbol viewBox="0 0 20 20" id="large-arrow">
      <path d="M13.25 10L6.109 2.58c-.268-.27-.268-.707 0-.979.268-.27.701-.27.969 0l7.83 7.908c.268.271.268.709 0 .979l-7.83 7.908c-.268.271-.701.27-.969 0-.268-.269-.268-.707 0-.979L13.25 10z"/>
    </symbol>

    <symbol viewBox="0 0 20 20" id="large-arrow-down">
      <path d="M17.418 6.109c.272-.268.709-.268.979 0s.271.701 0 .969l-7.908 7.83c-.27.268-.707.268-.979 0l-7.908-7.83c-.27-.268-.27-.701 0-.969.271-.268.709-.268.979 0L10 13.25l7.418-7.141z"/>
    </symbol>


    <symbol viewBox="0 0 24 24" id="jump-to">
      <path d="M19 7v4H5.83l3.58-3.59L8 6l-6 6 6 6 1.41-1.41L5.83 13H21V7z"/>
    </symbol>

    <symbol viewBox="0 0 24 24" id="expand">
      <path d="M10 18h4v-2h-4v2zM3 6v2h18V6H3zm3 7h12v-2H6v2z"/>
    </symbol>

  </defs>
</svg>

<div id="swagger-ui" style="overflow: auto"></div>
<div class="footer" id="footer">
	<div class="content">
    <div class="col">
      <img src="./webjars/springfox-swagger-ui/logo02.png" alt="LOGO" class="logo" />
    </div>

    <div class="col">
      <div class="title">
        About
      </div>
      <ul>
        <li>
          <a href="javascript: " id="about1" >About Us</a>
        </li>
      </ul>
    </div>

    <div class="col">
      <div class="title">
        Legal
      </div>
      <ul>
        <li>
          <a href="javascript: " id="legal1" >Legal Statement</a>
        </li>
        <li>
          <a href="javascript: " id="legal2" >User Agreement</a>
        </li>
        <li>
          <a href="javascript: " id="legal3" >Privacy Policy</a>
        </li>
        <li>
          <a href="javascript: " id="legal4" >AML Policy</a>
        </li>
      </ul>
    </div>
    <div class="col">
      <div class="title">
        Information
      </div>
      <ul>
        <li>
          <a href="javascript: " id="info1" >Fees</a>
        </li>
        <li>
          <a href="javascript: " id="info2" >Rules</a>
        </li>
        <li>
          <a href="javascript: " id="info3" >API Documentation</a>
        </li>
        <li>
          <a href="javascript: " id="info4" >Announcement</a>
        </li>
        <li>
          <a href="javascript: " id="info5" >FAQ</a>
        </li>
      </ul>
    </div>
    <div class="col">
      <div class="title">
        Contact
      </div>
      <ul>
        <li>
          <a href="javascript: " id="contact1" >Support</a>
        </li>
      </ul>
    </div>
  </div>
</div>

<script src="webjars/springfox-swagger-ui/swagger-ui-bundle.js?v=2.8.0-SNAPSHOT"> </script>
<script src="webjars/springfox-swagger-ui/swagger-ui-standalone-preset.js?v=2.8.0-SNAPSHOT"> </script>
<script src="webjars/springfox-swagger-ui/springfox.js?v=2.8.0-SNAPSHOT"> </script>
<script>
  //不能加window.onload

  //首页地址
  let homeUrl = `/xdaexpage/exchange/exchange.html#/`
  
  const json = {
    'homeUrl': homeUrl,
    'about': {
      'about1': homeUrl + 'home/about'
    },
    'legal': {
      'legal1': homeUrl + 'home/policy/legal',
      'legal2': homeUrl + 'home/policy/userAgreement',
      'legal3': homeUrl + 'home/policy/privacyPolicy',
      'legal4': homeUrl + 'home/policy/amlPolicy'
    },
    'information': {
      'info1': homeUrl + 'home/fees',
      'info2': homeUrl + 'home/rules',
      'info3': homeUrl + 'home/api',
      'info4': homeUrl + 'home/announcement',
      'info5': homeUrl + 'home/faq'
    },
    'contact': {
      'contact1': homeUrl + 'home/support'
    }
    
  }
  document.getElementById('about1').href = json.about.about1;

  document.getElementById('legal1').href = json.legal.legal1;
  document.getElementById('legal2').href = json.legal.legal2;
  document.getElementById('legal3').href = json.legal.legal3;
  document.getElementById('legal4').href = json.legal.legal4;

  document.getElementById('info1').href = json.information.info1;
  document.getElementById('info2').href = json.information.info2;
  document.getElementById('info4').href = json.information.info4;
  document.getElementById('info5').href = json.information.info5;

  document.getElementById('contact1').href = json.contact.contact1;

  localStorage.setItem('homeUrl', JSON.stringify(json['homeUrl']))

</script>

</body>

</html>

