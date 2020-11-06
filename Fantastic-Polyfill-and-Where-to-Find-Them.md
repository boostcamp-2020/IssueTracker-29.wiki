## process is not defined?
![how can this happen to me](https://user-images.githubusercontent.com/46532449/98321626-ea807580-2028-11eb-8463-d2b0c4da5725.png)

npm 모듈을 사용하다보면 분명 브라우저에서 지원한다고 적혀있는데? 왜 내가 깔면 이런 게 뜰까?

왜 노드에서만 쓸 수 있는 path를 요구하는걸까?

## 원인
만일 웹팩 버전에 대해서 이전부터 세심히 관리를 해온 분들이 아니라면 최신 버전인 웹팩 버전 > 5를 사용중일 겁니다. 2020년 10월에 출시된 버전입니다. 현재 5.4까지 나와있습니다. 

![fantastic](https://user-images.githubusercontent.com/46532449/98326934-beb7bc80-2035-11eb-8feb-61fcbc01da8a.png)

처음에 웹팩이 나왔을 때는 FE가 살기 좋지 못한 환경이었습니다.
* 모든 모듈은 node.js 런타임을 돌리기 위해서 만들어진 상태였습니다. 
* 당연히 브라우저는 node.js의 환경을 지원하기 위해 만들어진 모듈(OS, Process...) 을 알 수 없습니다.

그래서 브라우저에서 npm 모듈을 구동하는 것을 목표로 만들어진 웹팩은 태생적으로 node.js를 의식하지 않을 수 없었습니다. 웹팩은 사용자의 설정과는 별도로 번들링을 하는 과정에서 node.js 전용 모듈에 대한 폴리필을 자동으로 수행하도록 하는 메커니즘으로 작동되었습니다. 

## 그러나...
상황이 달라졌습니다. 

![react rank](https://user-images.githubusercontent.com/46532449/98324335-4d750b00-202f-11eb-81e9-33006fb84eb2.png)

리액트, 뷰, 앵귤러 등 다양한 FE를 위한 모듈이 출시된 이후로 활발히 사용되는 중이며, 그 중 리액트는 npm에서 가장 영향력있는 모듈을 뽑을 때 항상 순위권에 들어가는 모듈이 될 만큼 npm에서 브라우저 지원은 중요한 이슈가 되었습니다. 출시 이후부터 지금까지 리액트의 다운로드 수를 기록한 그래프입니다. 

이로 인해서 웹팩은 중요한 결정을 내립니다.

## 웹팩 5

![webpack](https://user-images.githubusercontent.com/46532449/98321727-24ea1280-2029-11eb-9236-a686931aa1a1.png)

웹팩 5는 2018년 웹팩 4 이후 처음으로 출시된 최신 메이저 버전이며 다양한 기능 변경 및 성능 개선을 갖고 왔습니다. 그 중에서 주목할 것은 앞서 언급한 node.js를 위한 폴리필을 제거한다는 것입니다. 이제 브라우저에서 사용하기 위한 패키지가 충분히 많아졌고, 폴리필을 위한 거대한 양의 코드를 웹팩에 탑재하는 것은 관리하기도 어렵고 웹팩을 거대하게 만들었기 때문입니다. 

## 그렇다면 저희는 어떻게 해야하죠?
![popcorn](https://user-images.githubusercontent.com/46532449/98329066-a9915c80-203a-11eb-9a93-3bed1724b0ae.png)

![browserify](https://raw.githubusercontent.com/browserify/browserify/master/assets/logo.png)

다행히도 웹팩은 자동으로 폴리필을 해주는 것을 지원중단했을 뿐이고 직접 폴리필 하는 것을 막지는 않았습니다. 다양한 폴리필 모듈이 여전히 우리에게 제공되고 있고, 우리가 해야할 일은 이를 구현하는 것입니다. 다양한 방법이 존재하겠으나 그 중에서 두 가지를 소개하겠습니다.

## resolve.fallback
![fallback](https://user-images.githubusercontent.com/46532449/98335059-9769eb00-2047-11eb-8b25-54a513188fc2.png)

resolve.fallback은 자체적으로 웹팩이 내용물을 resolve하는 과정에서 이해하지 못하는 구문이 나올 때 fallback을 해줍니다. 아래의 ProvidePlugin과는 달리 단순히 패키지를 위해서 만들어진 것이 아니라 보다 범용성이 있는 구성입니다. 웹페이지에서는 예시로 node.js의 __dirname을 path.resolve로 해결하고 있는 것을 등록하였습니다.

## webpack.ProvidePlugin

![provider](https://user-images.githubusercontent.com/46532449/98335062-98028180-2047-11eb-9fcd-d84715b5d8ba.png)

위와는 달리 webpack에서 기본으로 제공하는 플러그인으로, 파일 내부에 자동으로 해당 패키지를 임포트합니다. 

## 예시
![예시](https://user-images.githubusercontent.com/46532449/98334965-67224c80-2047-11eb-936a-7380cb96881e.png)

path의 경우 path-browserify를 사용해서 fallback 처리를 해주고 있습니다. browserify는 webpack과 같은 bundler인데, 다양한 node.js 전용 폴리필 패키지를 공개하고 있어 이를 사용할 수 있었습니다. path-browserify는 이름에서 보이는 바와 같이 path를 polyfill해주는 패키지입니다. browserify에 대한 더 자세한 설명은 http://browserify.org/ 및 이곳에 링크되어있는 GitHub 저장소의 README를 확인하시면 됩니다.

반면 process는 플러그인의 목적과 같이 단순히 'process/browser'라는 이름만을 명기하는 것을 확인할 수 있습니다. 