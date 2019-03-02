# windows 에서 gutenberg  설치
* gutenberg source 다운로드/압축해제 : https://pypi.org/project/Gutenberg/#files
* setup.py 파일의 아래 code 의 bold 부분 추가
>  long_description=open('README.rst', **encoding='utf-8'**).read(),
* setup.py 가 잇는 디렉터리에서 설치 : pip install .

# colab 에 google drive 를 mount 하기
- https://zzsza.github.io/data/2018/08/30/google-colab/#%EA%B5%AC%EA%B8%80-%EB%93%9C%EB%9D%BC%EC%9D%B4%EB%B8%8C%EC%99%80-colab-%EC%97%B0%EB%8F%99