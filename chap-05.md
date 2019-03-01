# windows 에서 gutenberg  설치
* gutenberg source 다운로드/압축해제 : https://pypi.org/project/Gutenberg/#files
* setup.py 파일의 아래 code 의 bold 부분 추가
>  long_description=open('README.rst', **encoding='utf-8'**).read(),
* setup.py 가 잇는 디렉터리에서 설치 : pip install .
