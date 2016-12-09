


오류대처법
invalid cp949 character에러 발생시

> ass --watch **-E UTF-8** common.sass:common.css
http://mytory.net/archives/9653


'Run with -trace to see the full backtrace'발생시 

First you need to install the Ruby DevKit from here http://rubyinstaller.org/downloads/ (left hand side, towards the bottom, pick the one for X64 bit). Installing is a little confusing, but this site helped a lot http://rubyonwindowsguides.github.io/book/ch02-04.html.

Execute the instructions for both the "init" and the "install" files. Inside the devkit dir, run:
> $ ruby dk.rb init

> $ ruby dk.rb install

다운로드 링크
http://stackoverflow.com/questions/22730098/loaderror-on-line-55-of-c-cannot-load-such-file-wdm-run-with-trace-to



<h1>
  <strong>SCSS 기본환경</strong>
</h1>
<p>Ruby</p>
루비 설치 되지 않을 때 명령어: gem source -a http://rubygems.org/
<h2>
  <strong>루비설치</strong>
</h2>
<h3>Scss for Windows</h3>
<p>
  <span style="color: rgb(92,92,92);">sass를 사용하기 위해서는 컴파일러가 필요합니다. sass컴파일러는 기본적으로 Ruby 언어를 기반으로 만들어졌기 때문에 sass 컴파일러를 동작시키기 위해 Ruby 최신버전이 필요합니다. Ruby는 아래 사이트에서 바로 받을 수 있습니다.</span>
</p>
<p>
  <span style="color: rgb(92,92,92);">설치가 끝나셨으면 </span>
  <strong style="text-align: center;">"Window Key + R"</strong>
  <span style="color: rgb(92,92,92);"> 버튼을 눌러 실행창을 띄우시고 실행창에 </span>
  <strong style="text-align: center;">"cmd"</strong>
  <span style="color: rgb(92,92,92);">라고 타이핑해 command 창을 띄웁니다.</span>
</p>
<p>다운로드 경로: <a href="http://rubyinstaller.org/downloads/">http://rubyinstaller.org/downloads/</a>
</p>
<p> </p>
<p>루비를 기반으로 돌아가는 Sass 이며 windows 환경에서 ruby를 설치해줘야합니다.</p>
<p>
  <a href="https://github.com/demun/FrontEndStudy/blob/master/document/Sass/images/ruby_install.png">
    <ac:image ac:alt="이미지">
      <ri:url ri:value="https://github.com/demun/FrontEndStudy/raw/master/document/Sass/images/ruby_install.png"/>
    </ac:image>
  </a>
</p>
<p>설치 중간에 나오는 환경변수 자동등록을 체크해주세요.</p>
<p> </p>
<p>
  <strong style="text-align: center;">
    <ac:emoticon ac:name="information"/>
    <span style="color: rgb(92,92,92);"> </span>설치후 확인방법 ruby -v</strong>
</p>
<p>
  <strong style="text-align: center;">
    <ac:image ac:height="363" ac:width="597">
      <ri:url ri:value="http://cfile26.uf.tistory.com/image/2704C64F5629F60611022F"/>
    </ac:image>
  </strong>
</p>
<h3>
  <strong>Scss for Mac</strong>
</h3>
<p>맥에서는 루비가 기본 내장되어있기 때문에 따로 루비를 설치하실 필요가 없습니다.</p>
<p>터미널을 실행후 "gem install sass" 라고 입력해주면 자동으로 설치가 됩니다.</p>
<table class="wrapped">
  <colgroup>
    <col/>
  </colgroup>
  <tbody>
    <tr>
      <th>
        <pre>
          <code>ERROR:  While executing gem ... (Gem::FilePermissionError)</code>
        </pre>
        <pre>
          <code>You don't have write permissions for the /Library/Ruby/Gems/2.0.0 directory.</code>
        </pre>
      </th>
    </tr>
  </tbody>
</table>
<p>라는식의 에러가 난다면 sudo gem install sass 라고 입력해 주고 맥로그인할때 입력하는 비밀번호를 입력하면 설치가 잘 됩니다.</p>
<h2>
  <strong>SASS설치</strong>
</h2>
<p>루비 설치 후에 cmd창에서</p>
<table class="wrapped">
  <colgroup>
    <col/>
  </colgroup>
  <tbody>
    <tr>
      <th>gem install sass</th>
    </tr>
  </tbody>
</table>
<p>라고 입력해주면 자동으로 설치가 됩니다.</p>
<p>
  <ac:image ac:alt="이미지">
    <ri:url ri:value="https://github.com/demun/FrontEndStudy/raw/master/document/Sass/images/cmd1.png"/>
  </ac:image>
</p>
<p>
  <ac:image ac:alt="이미지">
    <ri:url ri:value="https://github.com/demun/FrontEndStudy/raw/master/document/Sass/images/cmd2.png"/>
  </ac:image>
</p>
<p>
  <ac:emoticon ac:name="information"/>
  <span style="color: rgb(92,92,92);"> </span>설치후 확인방법 </p>
<table class="wrapped">
  <colgroup>
    <col/>
  </colgroup>
  <tbody>
    <tr>
      <th>
        <strong style="text-align: center;">sass -v</strong>
      </th>
    </tr>
  </tbody>
</table>
<h3>
  <br/>Compass(SASS 플러그인) 설치</h3>
<table class="wrapped">
  <colgroup>
    <col/>
  </colgroup>
  <tbody>
    <tr>
      <th>gem install compass</th>
    </tr>
  </tbody>
</table>
<h1>
  <strong style="font-size: 24.0px;">
    <br/>컴파일 방법</strong>
</h1>
<p>
  <strong style="text-align: center;">"Window Key + R"</strong>
  <span style="color: rgb(92,92,92);"> 버튼을 눌러 실행창을 띄우시고 실행창에 </span>
  <strong style="text-align: center;">"cmd"</strong>
  <span style="color: rgb(92,92,92);">라고 타이핑해 command 창을 띄웁니다.</span>
</p>
<ol>
  <li>
    <p>
      <span style="color: rgb(92,92,92);">
        <span style="color: rgb(92,92,92);"> </span>
      </span>workspace의 sass 폴더로 이동</p>
    <table class="wrapped">
      <colgroup>
        <col/>
      </colgroup>
      <tbody>
        <tr>
          <th>cd * \workspace\hancom\src\main\webapp\css\sass</th>
        </tr>
      </tbody>
    </table>
  </li>
  <li>
    <p>해당 경로 이동후 (scss파일에 변경이 있을때마다 css파일로 자동 컴파일 해주는 명령문이다.)</p>
    <table class="wrapped">
      <colgroup>
        <col/>
      </colgroup>
      <tbody>
        <tr>
          <th>compass watch --output-style compressed</th>
        </tr>
      </tbody>
    </table>
    <p>
      <ac:emoticon ac:name="red-star"/> compressed로 컴파일 할시 가독성이 떨어지는 컴파일이 이루어지므로 CSS이 제대로 컴파일 되었는지 확인하고 싶을시에는 좌측의 명령문을 쓰도록 한다.  "compass watch" </p>
    <p> </p>
  </li>
</ol>
<p>
  <span style="color: rgb(92,92,92);">
    <ac:emoticon ac:name="information"/> 정상 컴파일 시 보여지는 화면</span>
</p>
<p>
  <ac:image>
    <ri:attachment ri:filename="image2016-11-23 10:19:28.png"/>
  </ac:image>
</p>
<p> </p>
<h1>
  <strong>CSS / SCSS 구조</strong>
</h1>
<p>
  <ac:image ac:border="true" ac:height="407" ac:width="373">
    <ri:attachment ri:filename="image2016-11-23 9:59:32.png"/>
  </ac:image>
</p>
<table class="relative-table wrapped" style="width: 42.34%;">
  <colgroup>
    <col style="width: 13.74%;"/>
    <col style="width: 86.25%;"/>
  </colgroup>
  <tbody>
    <tr>
      <th>*. css</th>
      <th> 실제 웹 페이지의 화면에 스타일을 뿌려지는 파일</th>
    </tr>
    <tr>
      <th>*.scss</th>
      <td>*.css 파일로 컴파일 해주는 스타일 원본 관리 파일</td>
    </tr>
    <tr>
      <th>_*.scss</th>
      <td>*.scss파일에서 인클루드하는 공통 요소(색상, 폰트, 이미지경로, html reset)</td>
    </tr>
    <tr>
      <th colspan="1">config.rb</th>
      <td colspan="1">compass 작업 설정 파일</td>
    </tr>
  </tbody>
</table>
<p>
  <ac:emoticon ac:name="red-star"/> *_global파일들은 영문 스타일</p>
<h2>Windows 환경에서 한글(CP949) 오류 발생 시, 언어 인코딩 UTF-8로 설정</h2>
<table class="wrapped">
  <colgroup>
    <col/>
  </colgroup>
  <tbody>
    <tr>
      <th>
        <pre>$ sass -E utf-8 sass/style.scss css/style.css <span class="pl-c" style="color: rgb(150,152,150);"># 인코딩 옵션 설정 -E utf-8</span>
        </pre>
      </th>
    </tr>
  </tbody>
</table>
<div class="highlight highlight-source-shell">
  <pre> </pre>
</div>
<hr/>
<p> </p>
<p>설치관련 참조글</p>
<p>
  <a href="https://github.com/demun/FrontEndStudy/blob/master/document/Sass/docs/01_Sass_Setting.md">https://github.com/demun/FrontEndStudy/blob/master/document/Sass/docs/01_Sass_Setting.md</a>
</p>
<p>
  <a href="https://velopert.com/1712">https://velopert.com/1712</a>
</p>
<p> </p>
<p>참조사이트</p>
<p>
  <a href="http://sass-lang.com/">http://sass-lang.com/</a>
</p>
<p>
  <a href="http://compass-style.org/">http://compass-style.org/</a>
</p>
<p> </p>
