윈도우에서 베가 에디터 빌드하기
https://velog.io/@jakeseo_me/%EC%9C%88%EB%8F%84%EC%9A%B0%EC%97%90%EC%84%9C-%EB%B2%A0%EA%B0%80-%EC%97%90%EB%94%94%ED%84%B0-%EB%B9%8C%EB%93%9C%ED%95%98%EA%B8%B0

깃허브
https://github.com/vega/editor
code에서 .zip 다운로드 또는 git bash에서 해당폴더에서 
[git bash]
>git clone https://github.com/vega/editor.git

빌드하는 방법?
리드미에 나와있듯이, git clone을 한 이후에 yarn을 치고 yarn start를 하면 된다.
(원래는) 근데, 빌드 과정 중에 쉘 스크립트를 수행하는 부분이 있다. 
그 부분 때문에 에러가 난다.
에러를 해결하기 위해 무언가 좀 설치해주고 쉘스크립트의 코드를 약간 바꾸어주어야 한다.

git bash를 설치하자.
git bash는 윈도우를 위한 깃 커멘드 창인데, 여러가지 리눅스 기본 명령어를 지원한다. 그리고 쉘파일의 실행도 가능하다.
wget을 설치해야 한다.
wget은 리눅스에서는 기본으로 제공되는 명령어인데, windows에는 없다. 그래서 설치해야 한다. 설치방법은 여기에 있다.
쉘파일의 내용을 좀 바꾸자
우리가 바꿔야 할 쉘 파일은 scripts/vendor.sh이다.

기존의 내용은 아래와 같다.

set -e

DATA=public/data
SPEC=public/spec
SCHEMA=schema

CWD=$(pwd)

echo "Copying data to '$DATA'."

if [ ! -d "$DATA" ]; then
  mkdir $DATA
fi

eval rsync -r "$CWD/node_modules/vega-datasets/data/*" $DATA

echo "Copy examples to '$SPEC'."

if [ ! -d "$SPEC" ]; then
  mkdir $SPEC
fi

# without v!
VEGA_VERSION=$(scripts/version.sh vega)
VEGA_LITE_VERSION=$(scripts/version.sh vega-lite)

pushd /tmp
wget https://github.com/vega/vega/archive/v$VEGA_VERSION.tar.gz -O vega.tar.gz
wget https://github.com/vega/vega-lite/archive/v$VEGA_LITE_VERSION.tar.gz -O vl.tar.gz
tar xzf vega.tar.gz vega-$VEGA_VERSION/docs
tar xzf vl.tar.gz vega-lite-$VEGA_LITE_VERSION/examples vega-lite-$VEGA_LITE_VERSION/site/_data
popd

eval rsync -r "/tmp/vega-$VEGA_VERSION/docs/examples/*.vg.json" "$SPEC/vega"
eval rsync -r "/tmp/vega-lite-$VEGA_LITE_VERSION/examples/specs/*.vl.json" "$SPEC/vega-lite/"

cp "/tmp/vega-lite-$VEGA_LITE_VERSION/site/_data/examples.json" "$SPEC/vega-lite/index.json"
cp "/tmp/vega-$VEGA_VERSION/docs/_data/examples.json" "$SPEC/vega/index.json"

수정
----------------------------------------------------------------------------------------------------------
#!/usr/bin/env bash

set -e

DATA=public/data
SPEC=public/spec
TMP=tmp
SCHEMA=schema

CWD=$(pwd)

echo "Copying data to '$DATA'."

if [ ! -d "$DATA" ]; then
  mkdir $DATA
  mkdir $TMP
fi

eval cp -r "$CWD/node_modules/vega-datasets/data/*" $DATA

echo "Copy examples to '$SPEC'."

if [ ! -d "$SPEC" ]; then
  mkdir $SPEC
fi

# without v!
VEGA_VERSION=$(scripts/version.sh vega)
VEGA_LITE_VERSION=$(scripts/version.sh vega-lite)

cd ./tmp
wget https://github.com/vega/vega/archive/v$VEGA_VERSION.tar.gz -O vega.tar.gz
#에러 duplicate 에러 별도에서 다운로드 사용, -O 옵션 작동이 안됨
wget https://github.com/vega/vega-lite/archive/v$VEGA_LITE_VERSION.tar.gz -O vl.tar.gz
#에러 duplicate 에러 별도에서 다운로드 사용, -O 옵션 작동이 안됨
tar xzf vega.tar.gz vega-$VEGA_VERSION/docs
tar xzf vl.tar.gz vega-lite-$VEGA_LITE_VERSION/examples vega-lite-$VEGA_LITE_VERSION/site/_data
#에러 tar 풀때 폴더 생성이 안됨, 수작업 생성해서 작업해야
cd ..

eval cp -r "./tmp/vega-$VEGA_VERSION/docs/examples/*.vg.json" "$SPEC/vega"
eval cp -r "./tmp/vega-lite-$VEGA_LITE_VERSION/examples/specs/*.vl.json" "$SPEC/vega-lite/"

cp "./tmp/vega-lite-$VEGA_LITE_VERSION/site/_data/examples.json" "$SPEC/vega-lite/index.json"
cp "./tmp/vega-$VEGA_VERSION/docs/_data/examples.json" "$SPEC/vega/index.json"

yarn
yarn start
