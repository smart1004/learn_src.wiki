 
smart1004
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


    Microsoft Windows [Version 10.0.16299.192]
    (c) 2017 Microsoft Corporation. All rights reserved.

    C:\Users\kusun>cd D:\home

    C:\Users\kusun>git commit -a -m "etc"
    fatal: Not a git repository (or any of the parent directories): .git

    C:\Users\kusun>d:

    D:\home>git commit -a -m "etc"
    [master 5178a55] etc
    35 files changed, 4292 insertions(+), 78 deletions(-)
    create mode 100644 cnn/Day_01_01_softmax_iris_quiz.py
    create mode 100644 tf_3min/03 - TensorFlow Basic/01 - Basic.py
    create mode 100644 tf_3min/03 - TensorFlow Basic/02 - Variable.py
    create mode 100644 tf_3min/03 - TensorFlow Basic/03 - Linear Regression.py
    create mode 100644 tf_3min/04 - Neural Network Basic/01 - Classification.py
    create mode 100644 tf_3min/04 - Neural Network Basic/02 - Deep NN.py
    create mode 100644 tf_3min/04 - Neural Network Basic/03 - Word2Vec.py
    create mode 100644 tf_3min/05 - TensorBoard, Saver/01 - Saver.py
    create mode 100644 tf_3min/05 - TensorBoard, Saver/02 - TensorBoard.py
    create mode 100644 tf_3min/05 - TensorBoard, Saver/03 - TensorBoard2.py
    create mode 100644 tf_3min/06 - MNIST/01 - MNIST.py
    create mode 100644 tf_3min/06 - MNIST/02 - Dropout.py
    create mode 100644 tf_3min/07 - CNN/01 - CNN.py
    create mode 100644 tf_3min/07 - CNN/02 - tf.layers.py
    create mode 100644 tf_3min/08 - Autoencoder/01 - Autoencoder.py
    create mode 100644 tf_3min/09 - GAN/01 - GAN.py
    create mode 100644 tf_3min/09 - GAN/02 - GAN2.py
    create mode 100644 tf_3min/10 - RNN/01 - MNIST.py
    create mode 100644 tf_3min/10 - RNN/02 - Autocomplete.py
    create mode 100644 tf_3min/10 - RNN/03 - Seq2Seq.py
    create mode 100644 tf_3min/10 - RNN/ChatBot/chat.py
    create mode 100644 tf_3min/10 - RNN/ChatBot/config.py
    create mode 100644 tf_3min/10 - RNN/ChatBot/data/chat.log
    create mode 100644 tf_3min/10 - RNN/ChatBot/data/chat.voc
    create mode 100644 tf_3min/10 - RNN/ChatBot/dialog.py
    create mode 100644 tf_3min/10 - RNN/ChatBot/model.py
    create mode 100644 tf_3min/10 - RNN/ChatBot/train.py
    create mode 100644 tf_3min/11 - Inception/predict.py
    create mode 100644 tf_3min/11 - Inception/retrain.py
    create mode 100644 tf_3min/12 - DQN/agent.py
    create mode 100644 tf_3min/12 - DQN/game.py
    create mode 100644 tf_3min/12 - DQN/model.py

    D:\home>
    D:\home>
    D:\home>
    D:\home>git remote add origin https://github.com/smart1004/learn_src.git
    fatal: remote origin already exists.

    D:\home>git push -u origin master
    Counting objects: 51, done.
    Delta compression using up to 8 threads.
    Compressing objects: 100% (50/50), done.
    Writing objects: 100% (51/51), 59.50 KiB | 4.25 MiB/s, done.
    Total 51 (delta 4), reused 0 (delta 0)
    remote: Resolving deltas: 100% (4/4), completed with 4 local objects.
    remote: This repository moved. Please use the new location:
    remote:   https://github.com/smart1004/learn_src.git
    To https://github.com/smart1004/learn_src_test.git
    7739f4b..5178a55  master -> master
    Branch 'master' set up to track remote branch 'master' from 'origin'.

    D:\home>git remote
    origin

    D:\home>git remote show origin
    * remote origin
    Fetch URL: https://github.com/smart1004/learn_src_test.git
    Push  URL: https://github.com/smart1004/learn_src_test.git
    HEAD branch: master
    Remote branch:
        master tracked
    Local branch configured for 'git pull':
        master merges with remote master
    Local ref configured for 'git push':
        master pushes to master (up to date)

    D:\home>git remote rm origin

    D:\home>git remote

    D:\home>git remote add origin https://github.com/smart1004/learn_src.git

    D:\home>