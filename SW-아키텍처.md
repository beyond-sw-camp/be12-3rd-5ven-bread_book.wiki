<html>
<body>
<h2>레이어드 아키텍처 구성도</h2>

![레이어트 drawio_2](https://github.com/user-attachments/assets/831ccd5a-fe97-45bb-87ac-7e574abab6ba)
<br>
<h3>
<strong>레이어드 아키텍처를 적용한 이유</strong>
</h3>
<p>레이어드 아키텍처를 적용하면서도 도메인형 디렉터리 구조를 활용하여 설계되었습니다. 이를 통해 얻을 수 있는 장점과 적용 이유를 다음과 같이 정리할 수 있습니다.</p>
<hr>
<h2><strong>1. 유지보수성과 확장성을 고려한 설계</strong></h2>
<p>레이어드 아키텍처는 기능별로 역할을 분리하여 코드가 체계적으로 정리되도록 도와줍니다.
<br><code>controller</code>, <code>service</code>, <code data-start="298" data-end="310">repository</code>, <code>model</code>을 각 도메인별(<code >member</code>, <code>product</code>, <code>order</code> 등)로 분리하여 구성하였습니다.
</p>

<p>이러한 구조를 선택한 이유는:</p>
<ul>
<li>책임이 분리된 코드 구조를 유지할 수 있음.</li>
<li> 특정 기능 추가 또는 수정 시, 관련된 도메인에서만 작업하면 되므로 유지보수가 쉬움.</li>
<li>새로운 기능(예: <code data-start="504" data-end="512">review</code> 도메인 추가) 도입이 용이함.</li>
</ul>
<hr>
<h2><strong>2. 도메인별 코드 분리를 통한 높은 응집도</strong></h2>
<p>일반적인 레이어드 아키텍처에서는 모든 <code>Controller</code>, <code>Service</code>, <code>Repository</code>가 하나의 패키지에 모여있는 경우가 많습니다. 하지만, 우리는 도메인형 디렉터리 구조를 적용하여 이를 개선하였습니다.</p>
<ul>
<li> 도메인별(<code>member</code>, <code>order</code>, <code>chatting</code> 등)로 관련된 기능을 한곳에 모아 응집도를 높임.
</li>
<li> 특정 도메인의 변경이 다른 도메인에 영향을 최소화하도록 설계.</li>
<li> 코드베이스가 커지더라도 각 도메인의 책임이 명확하므로 개발이 용이.</li>
</ul>
<blockquote>
<p>📌 <strong>도메인 단위로 나누었기 때문에, 도메인 주도 개발(DDD)와 연계할 수 있으며, 향후 마이크로서비스 아키텍처(MSA)로 확장하기에도 용이한 구조임.
</p>
</blockquote>
<hr>
<h2><strong>3. 계층 간 명확한 역할 분리로 관심사 분리</strong></h2>
<p>각 계층(Controller, Service, Repository)의 역할을 명확히 분리하여 유지보수성을 극대화하였습니다.</p>

계층 | 역할 | 설명
-- | -- | --
Controller | API 엔드포인트 | 사용자의 요청을 받고 Service 계층과 통신
Service | 비즈니스 로직 | Repository와 상호작용하며 핵심 로직 수행
Repository | 데이터 접근 | DB와 직접적으로 연결되어 데이터를 관리
Model | 데이터 구조 | 엔티티 및 DTO를 정의

<p>이러한 계층 분리를 통해 각 계층이 독립적으로 테스트 가능하며, 하나의 계층에서 변경이 일어나더라도 다른 계층에 미치는 영향을 최소화할 수 있음.</p>
<hr>
<h2><strong>4. 글로벌 설정과 공통 모듈을 분리하여 재사용성 극대화</strong></h2>
<p>global패키지는 공통적인 기능(예: 예외 처리, 공통 응답, 필터 등)을 관리하는 역할을 합니다.</p>
<ul>
<li>global/response: 모든 API 응답을 BaseResponse> 형태로 일관되게 유지.</li>
<li>global/handler: 예외 처리를 일관성 있게 적용하여 유지보수성 향상.</li>
<li>global/config: 프로젝트 전반의 설정을 중앙에서 관리.</li></ul>
<blockquote>
<p>📌 <strong>이렇게 공통 기능을 전역(global) 패키지로 분리함으로써, 각 도메인은 비즈니스 로직에만 집중할 수 있도록 설계되었습니다.</p>
</blockquote>
</body>
</html>






