 
smart1004
https://opentutorials.org/course/1492


ㅇ로컬에 설치하다
ㅇ아래는 git으로 블로거를 만드는 거다.
http://blog.naver.com/complusblog/221022016430

    git config --global user.name "smart1004"
    git config --global user.email "kusung25@??.com"


    _doc

    >git add .gitignore
    >git commit -m "added ignorefile"

    git commit -a -m "etc"

    smartfactory/README.md 
    ---
    echo "# learn_src_test" >> README.md
    git init
    git add README.md
    git commit -m "first commit"
    git remote add origin https://github.com/smart1004/learn_src.git
    git push -u origin master


http://fsd-jinss.tistory.com/41?category=708503

 

    D:\home>git commit -a -m "etc"
    [master 5178a55] etc
    35 files changed, 4292 insertions(+), 78 deletions(-)
    create mode 100644 cnn/Day_01_01_softmax_iris_quiz.py
    create mode 100644 tf_3min/03 - TensorFlow Basic/01 - Basic.py
    create mode 100644 tf_3min/03 - TensorFlow Basic/02 - Variable.py
 
    D:\home>git remote add origin https://github.com/smart1004/learn_src.git
    fatal: remote origin already exists.

    D:\home>git push -u origin master 

    D:\home>git remote
    origin

    D:\home>git remote show origin
    * remote origin
    Fetch URL: https://github.com/smart1004/learn_src_test.git
    Push  URL: https://github.com/smart1004/learn_src_test.git  

    D:\home>git remote rm origin
    D:\home>git remote
    D:\home>git remote add origin https://github.com/smart1004/learn_src.git
    D:\home>


### 새로운 폴더에서 git 시작하기(로컬 pc입장) #1
    PD255922@DEVPD255922 MINGW64 /c/home2
    $ git config --global user.name "smart1004"
    PD255922@DEVPD255922 MINGW64 /c/home2
    $ git config --global user.email "kusung25@naver.com"

    PD255922@DEVPD255922 MINGW64 /c/home2    $ git init
    Initialized empty Git repository in C:/home2/.git/
    PD255922@DEVPD255922 MINGW64 /c/home2 (master)

    $ git remote add origin https://github.com/smart1004/learn_src.git
    PD255922@DEVPD255922 MINGW64 /c/home2 (master)
    $

