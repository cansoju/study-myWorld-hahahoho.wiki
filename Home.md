<<170830>>




! 코드로 그리기
window = UIWindow(frame: UIScreen.main.bounds)
        window?.backgroundColor = UIColor.white
        window?.rootViewController = UIViewController()
        window?.makeKeyAndVisible()
        
        let view = UIView(frame: CGRect(x: 0, y: 0, width: 320, height: 320))
        view.backgroundColor = UIColor(red: 0.173, green: 0.655, blue: 0.961, alpha: 1.000)
        window?.addSubview(view) 



UIView.nib -> UIView 바이너리. 

iOS Bundle -> SampleApp.app

optional -> enum


var a: Int? = nil
var s: String? = nil
print("\(a) \(s)")

var a: Int? = 42
var s: String? = "aaa"
print("\(a) \(s)")

if a != nil{
     print(a)
}

if let a = a {
     print(a)
}
if let a = a, let s = s {
     print("\(a) \(s)")
}

if let a = a, let s = s {
     print("\(a!) \(b!)")
}

var c: String? = "Hello"
switch (c) {
     case .nonn: print("None")
     case .some(let value): print("Some - \(value)")
}
break: 불필요. Default
fallthrough

var x: String! = "Hello"

1. loadView를 통해
2. 인터페이스 빌더
FirstController.xib
FirstController.viewDidLoad
super.onCreate(saveBundle)

Class FirstController: UIVeiwController {
     func touched(){
          print("touched")
     }
     
     override func viewDidLoad() {
          super.viewDidLoad()
          
          //let buttons = view.subviews[0] as! UIButton
          //buttons.addTarget(self, action: #selector(touched), for: .touchUPInside)

     }
}

@IBAction func shorAlert(_ sender: UIButton){
     let alertController = UIActionController(title: "Alert!", message: "Really?", preferredStyle: .alert)
     // alerContoller. alert 객체 생성
     let okAction = UIAlerAction(title:"OK", style: .defualt)
     // okAction. ok 경우의 수 생성
     let cancelAction = UIAlerAction(title: "Cancel", style: .cancel, handler: {(alertAction) in
          print("cancel")
     // cancel. canscel 경우의 수 생성
     })

     alerController.addAction(okAction)
     //alerConroller에 ok 경우의 수 추가
     alerController.addAction(cancelAction)
     //alerConroller에 cancle 경우의 수 추가
     present(alerController, animated:true)
}

action = { _ in
slef.myLabel.text = "action!"
}

---

Bundle
? nil
? optional
UIApllicationMain/ UIAplication Delegate/ App Delegate/ UI window/ UI View Controller/ View
암시적 추출. Optional<String>: 매번 추출하는 것을 생략하기 위해 사용
죽인다. 필요에 의해. 예외처리
var n: Int = nil. 불가. 스위프트
var a: Int? = nil. 가능
선택형 값: 값. 존재/ 부재
바인딩= 맵핑
!: 강제 추출 연산자
Optional Binding
상속: 1. 만들고/ 2. 사용. 만든걸 바로사용하지 않음
단축키. 뷰 관련 코드 보기: command + option + enter
단축키. 검색: command + shift + o
뷰의 분개: 뷰/ 컨트롤러
결합: 느슨/ 강한
delegate 패턴
스토리보드. 단점: 로딩속도. 파일 분리
Xcode. 단점: 순환참조. 사용자. 직접 관리. ARC 관리 안함
프로그램 초기화: 헤더. 세팅. 로드. 참조

참고. zeplin app: 협업 툴
참고. hero: 애닝메이션 라이브러리. github

개. 내 모국어가 영어였더라면. 표준 언어가 지금 내 모국어 였더라면
개. 알고싶다. 절실히. 하지만 안하고 싶다. 공부는. 고생은.
개. 디자인 변경. 수준: 색상. 스킨. 위치. 구조.
개. 수요일 오후. 드디어 내가 기대하던 교육 내용. 이것도 극도의 어려움


---
레퍼런스/ 액션

--- 자습
클래스 용도. 호출: 이벤트. 값이 입력된 경우. 
#import/ myObject: SuperClass
UIApplication
	UIApplicationDelegate
	UIWindow
	UIScreen
UIResponder
@interface @end
	@implementation @end
- (BOOL)
	- (void)
NSDictionary
Strong
nonatomic
nil
int main( )
@autoreleasepool

<<0831>
? ViewController 추가 -> controller 별도의 파일 생성 -> 연결. Identify inspector
? delegate

dataSource. delegate. protocal
extension= category. 타 언어

위계관계
	View/ TableView/ Cell/ ImageView
연결
	class
	identify
뷰 종류
ViewController/ TableViewController/ NavigationController
생성 방법
	Storyboard
	XID
extension
	DataSource
	Delegate
교육 항목
	Table
	Picker
	배경색상 변경. ObjC
	텍스트 필드. 키보드. NotificationCenter
복습 방식

	1. Table: XIB. ViewController. TableView. text
	2. Table: Storyboard. TableView. text

			3. Table: Storyboard. TableView. image
			4. Table: Storyboard. TableView. image + label

		5. Table: Storyboard. TableViewController. text
		5. Table: Storyboard. TableViewController. image + label
		6. Table: Storyboard. NavigationController. text

	7. Picker
	8. 경고창 띄우기
	9. Transition:  고급
	10. 추가 !!

	0.  OjbC 기본: 사전점검 문제 위주. 점심시간


View 와 코드의 연결
	코드
	드래그
Masterview.  대화면
코딩 파일 쪽개기. 기준
상속하고. 한정하고. 대입하고.. 모든 것을 순식간에
빈 값. nill. null

생. 키보드. 개인화. 개인/ 서비스. 예. 메모 용 키보드

? XIB: TableVIew/ Stroyboard: TableView+ TableViewCell
작업 순서
	1. 프로젝트 초기화
	2. 객체 생성
	3. 객체 초기화
	4. 객체 값 입력
	5. 반복: 2-4



UITableViewControl/ UITableViewCell

<<0901>
editor/ embed in
정보. ReactiveX. 코딩 트렌드. 책. RX 자바. 책.  함수형 반응형 프로그래밍
정보. Firebase. fabric

예제. 세팅
정보. Stack overflow. 레퍼런스 확인
UIResponder: UIView -> UIViewController -> Window -> AppDelegate
if { } : nil 방지
Thread. 멀티 코어 연산장치
Grand Central Dispatch
사전자료 구조 [ : ]


#import/#include: 반복 참조 야기	
id/ NSSting*
모든 변수는 포인터 타입. myVariable*
프로토콜: 특정이름 분류 메소드. 선언만 있는 메소드
@import: 전처리 지시어. 지정 내용을 현재파일에 포함
@interface: 클래스. 매서드 를 생성. 컴파일러에게 알려줌
@property: 클래스 내 변수에 접근가능하도로. 접근자 자동생성. getter. setter
@implementation: 구현. 메서드 작동 방식. 메서드 연관 상태 정의
@synthesize/ @dynimic
nonatomic/ atomic: 프로세스가 중단되거나 CPU에 의해 스와핑 되지 않음. 부하 유발. (객체 타입) 프로퍼티에 명시
weak/ strong: 약한 참조. 초기화 시점 불분명. 효율적/ 강한 참조. 뷰 컨트롤러 해제 시 까지 메모리 점유
init: 객체 초기화 메소드

정보:  트위터. 
View 도 .swift 로 구현





--- [] 자료
https://github.com/ourguide/iOS
2017 iOS를 위한 나의 환경 ??
Let's encrypt: https
--- [] 첫째날, 둘째날 파일 (중복 가능성 있음)


<<ObjectiveC>>
	Binding
macOS Package manager
- macports
- homebrew: code
contributer
? homebrew 설치 가능 항목 열람
visual code studio. 설치
code aa
vi 편집기
objective C
터미널. 기반. 설치. 실행. 파일 관리
macOS. command line
github. pw 긴. 고유. !love
https://github.com/ourguide/iOS
객체. 힙. 저장
포인터
인자
이름 규칙. objectiveC
오버로딩
리시버 셀렉터



printf("myLabel %aa\n", aa)
[myVar method] 수신자 메시지
객체. 포인터
interface. implementation. int main
코딩 트렌드. 앱. 머신러닝. 파이썬
메모리.관리. 종료. 방식. 수동
nonatomic
strong. weak
_name: 메모리 직접 접근. 동기화 안함
self.name: 프로퍼티. 접근자 메소드 정책 결정. 메모리 직접 접근 과 차이
프로퍼티. 가 그 프로퍼티. ObjC. Swift
레퍼런스 카운트. strong
동기화. nonatomic
인스턴스 변수 소속. 자신. 부모
반드시 사용. 인스턴스 변수 가 부모의 것일 경우 Setter
개. 뭘 모르는지도 모르는 상태
쓸때는 Setter. 읽을때는 직접
초기화 메소드
지연 초기화 기법. 효율
강의. 에너지. 노동. 코딩. 부가가치
null. nil. nullable. optional
에러. 컴파일. 런타임
0830>
@
int main(){}
ARC 정적 코드 분석. 컴파일러. 컴파일 시간. 코드 분석. 참조 계수 관련 코드 삽입
ARC/ MRC// GC
Garbage collection


참조 계수
autorelease
동적/ 정적.
 정적 필요 이유?
<리터럴 문법> NSString* myVar = @"Hello"
NSString* myVar = [[NSString alloc]initWithString: @"Hello"
NSArray va
var myArray = array<dataType>
var myArray = [dataType]
class. 타입
@interface @implementation
Reflection. JAva. C#. Introspection
class. 얻는. 방법
1. 타입. Class c1 = [Car class];
2. 객체
3. 문자열 Class C3 = NSClassFromString(@"Car")

! 타입 확인
! 동적 생성
<3_셀렉터>
메소드. 고유. 번호. 이름
int main(){}
SEL s1 = @selector(go);
SEL s2 = @selector(go:);
SEL s3 = @selector(g0:speed);
함수 포인터. 용도: 실행 시. 어떤 함수. 결정
메소드/ 함수= 수행 주체. 리시버. 필요
[p performSelector:@seleector(go:)]
개. 고통스러운 노동/ 고통스러운 이성미 단련
<타겟액션>
id target;
SEL action;
개. 화가난다. 어려움. 일방적
이벤트 리스너 기반. 핸들러 기반
이수미이수케이블목
<6_불변객체>
객체 생성. 이후. 내부 값 변경 없음
스레드에 안전하게 공유
상태가 변경되지 않음. 버그로 부터 안전
상태가 동일한 객체는 공유할 수 있다. Flyweight
* Java. 불변객체. String. 새로운 객체 생성 제공. 연산 제공/ 가변 클래스 타입 제공 NSNutableString...
[@"AAA" mutableCopy]

NSString. NSArray. NSDictionary
NSRange range = 0{,0}; 구조체/ 클래스
range. location = 0
NSMakeRange(1,2)
range.length = 0
s1 replace
한정. 정확한 작동을 위해/ 빠른 작동을 위해
언어. 구조. 단어. 숙어
초기화
[]
unreconized selector
개인 클래스 . 출력. 원하는 형태
description. 메소드. 오버라이딩
JAVa: Object.toString
레퍼런스 직접 사용/ 방어 복사본
프로토콜= 타 언어. 인터페이스
부모 클래스<프로토콜1, 프로토콜>
쓰기/ 읽기. 타입
zone
개. 저런 행동. 저린 기능. 왜 필요한지. 공감..
<7_프로토콜>
1. 타겟-액션(Selector)- 핸들러 기반
2. Delegate(Protocol)
개념: 두 개 이상의 객체 사이의. 약속. =  Java. interface
다른 객체의 변화에 대응을 하거나
다른 객체의 행동에 변화를 줄 수 있는 패턴.

@interface CLLocationManager: NSObject
@protocol CLLocationManagerDelegate
@property 
개. 기타 배우는 느낌. 속주
개. 지금. 내 머리로만/ 몸이 피곤한. 수준으로만. 받아들이면. 개선음없음
3. Delegate는 weak이어야 한다
@optional 실행시간에 수신 객체가 해당 셀렉터를 소유했는지 여부를 체크해야 한다.

<8_블록 프로그램>
개. 시험 걱정.
1. OjcC 문법 아님. C 문법. 애플에서 확장한
2. 함수 포인터. 정책으로 사용시 단점
     1) 매번 별도의 함수 정의 필요
     2) 추가 값 전달 불가
3. iOS, macOS 최신 기술은 블록을 통해서 제공
블록: 코드 덩어리. 참조. 변수
익명. 의 코드 전달. 외부의 코드를 암묵. 적으로 참조= 람다. = 클로져. 스위프트
시그니쳐. 예 함수 시그니쳐 포인터
void= var
사용자 다양한 정책.= 요구
정책은 함수의 인자를 통해서 전달 받는다
함수 포인터 인자
포인터. 지정자. 가리킨다
함수 객체 c++. 델리게이트  C#.  인터페이스 Java
개. 과식. 이해하기 힘든. 몸도 정신도 영혼도 피곤하다
<8_블록 프로그래밍 2>
type. name
closure
<9_KVC>
Key-Value Coding
간접 접근. 프로퍼티 나타내는 문자열 사용. 객체의 속성값에 접근
var user = {nameL "Tom"}
user.name
user["name"]

<10_KVO>
Key-Value Observing
특정 프로퍼티 값. 실행 시간. 에 변경된 사실을 통보. 받을 수 있다
[] 배열 형태. 클래스 사용
addObserver
인스턴스< 객체
didSet. willSet.

-------------
<<iOS>>
iOS 시작. 도 메인함수
UIApplication
iOS의 모든 설정: Info.plist
UIKit - Cocoa Touch Framwork
UIKit/UIKit.h = Foundation/Foundation.h
UIApllication 객체 생성: UIApplicationMain. AppDelegate
UIApllicationMain
클래스. 함수. 메소드. 인스턴스.. 객체
UIApplication 객체 생성
- UIApllicationMain
1. 변경. 발생 시. 알림
2. UI 초기화

UIView
     직접 생성
     let view = UIView(frame: CGRect(x:0, y:0, width:100, height:300))
     view.backgroundColor = UIColor.cyan
     window?.addSubview(view)

