Anaconda Prompt 
관리자 권한으로 실행
activate tf2    
(tf2) C:\home\pd255922>python -m pip install --upgrade pip    
(tf2) C:\home\pd255922>pip install --trusted-host pypi.python.org konlpy   
pip install konlpy   

    activate TF_CPU  
    jupyter notebook

    @@ 패키지를 로컬에 다운받아서 설치
    python setup.py install  

    pip install --trusted-host pypi.python.org <package_name>  
    conda install -c conda-forge seaborn : 얘는 에러안남
    conda install -c conda-forge tensorflow : 얘로 하면 에러 안난다.  
    conda install -c conda-forge nltk : 회사 vdi 설치 완료. 얘로 하면 에러 안난다.  

    pip install --trusted-host pypi.python.org ipykernel
    pip install --upgrade --trusted-host pypi.python.org pip  





    윈도우 버전 패키지 설치방법   
    https://www.lfd.uci.edu/~gohlke/pythonlibs/  
    pip install xgboost-0.7-cp35-cp35m-win_amd64.whl

    ipython  
    conda install ipython -y  

    ㅇ파이썬 가상환경 설정
    http://thrillfighter.tistory.com/387

    https://blog.naver.com/panzer05/221125355529

    Anaconda3-4.2.0-Windows-x86_64.exe  <== 얘를 설치함
    python3.5 


    conda config --set ssl_verify false   #실행
    conda update requests                    #실행
    # conda config --set ssl_verify true

    conda create -n tf2 pip python=3.5
    tf1 은 향후에 삭제해라 

    ## 관리자모드로 Anaconda Prompt를 실행한다.

    pip를 upgrade <===  Anaconda Prompt  에서 
    $ pip install --upgrade pip

    에러 발생
    CONNECTION FAILED for url <https://repo.continuum.io/

    3. 아나콘다 업데이트  <== 그런데 업그레이드가 잘 안되더라.  아래 세가지 명령어를 다 쳐보다.

    
    $ conda update conda 
    $ conda update --all
    $ conda update anaconda 


    conda update scikit-learn
    conda install scikit-learn

    conda update tensorflow

    conda install tensorflow
    conda install psycopg2

    conda install pandas
    conda install feather : 에러  얘는 다운로드해서 설치 했다

    conda install pandas
    conda install pylint
    conda install Pillow

    ****** 윈도우 버전 패키지 설치방법에 대한 설명이 있다.
    http://pythonkim.tistory.com/m/78

    http://iamaman.tistory.com/1467

    https://www.lfd.uci.edu/~gohlke/pythonlibs/



    conda create -n TF python=3.5 
    ---

    # To activate this environment, use
    #     $ conda activate TF
    # To deactivate an active environment, use
    #     $ conda deactivate

    $ conda activate TF : 실행한다
    --------
    conda install -c conda-forge tensorflow : 얘로 하면 에러 안난다.
    pip install tensorflow : 얘로 하면 에러 난다.

    https://uoa-eresearch.github.io/eresearch-cookbook/recipe/2014/11/20/conda/
    ---
    conda activate TF <p>
    conda install -c conda-forge keras
    conda install -c conda-forge statsmodels


Jupyter notebook 기본 경로 변경 방법  
1. Anaconda Prompt를 관리자 권한으로 실행하기   
2. jupyter notebook --generate-config 입력  
   (사용자 폴더에 .jupyter/jupyter_notebook_config.py 파일이 생성됨)  
3. 사용자 폴더에 .jupyter 폴더 진입  
4. jupyter_notebook_config.py 열기(메모장 등을 이용해서 열기)  
5. #c.NotebookApp.notebook_dir = '' 열찾기 ( 일일이 문장을 검색하지는 않겠지, 방법은 알아서 )  
6. 주석(#)제거  
7. '' 란 안에 원하는 폴더의 절대 경로 삽입. (c:\project)  
8. 저장 후 jupyter notebook 재실행  