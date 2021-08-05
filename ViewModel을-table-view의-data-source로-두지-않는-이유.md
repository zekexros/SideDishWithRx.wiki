# 뷰모델을 테이블 뷰의 data source로 하지 않는 이유

MVVM패턴을 이용하여 테이블 뷰를 사용한 앱을 만들다보면 테이블 뷰의 data source는 ViewModel이 아닌 ViewController입니다.
그렇다면 왜 ViewModel은 테이블 뷰의 data source가 될 수 없을까?
이 질문에 대한 개발자 Christina의 솔루션은 다음과 같습니다.

<br/>

> 나는 테이블 뷰의 data source는 ViewModel로 두지 않는다. data source는 ViewModel layer보단 View layer에 포함되어있는게 맞다. 주된 이유로는 data source 안에 UI항목들이 있기 때문이다(예를 들어 data source는 `UITableViewCell` 을 생성하고 반환). 통상적인 경험에 비추어 보았을 때 만약 class가 UI로 시작한다면 그것은 분명 ViewModel에 포함될 수 없다.
<br/>

View와 ViewModel은 반드시 분리되어야 합니다. 이것이 바로 MVVM의 정의입니다. 그리고 table view의 data source는 View의 일부이기 때문에 ViewModel의 일부로 둘 수 없습니다.
<br/>

하지만 UITableViewDataSource의 이름을 살펴보자면 이것이 View layer에 포함되어야 하는지에 대해 의문이 들수도 있습니다. 확실히 data source는 view layer에 속하지 않는다고 말할 수도 있습니다.

<br/>
UITableViewDataSource의 메소드들을 살펴봅시다.

`numberOfSectionsInTableView(_ tableView: UITableView) -> Int`

`tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int`

`tableView(_ tableView: UITableView, cellForRowAtIndexPath indexPath: NSIndexPath) -> UITableViewCell`

이 메소드들이 공통적으로 갖고있는것은 무엇일까요?    
보이는 메소드들과 더불어 data source 프로토콜 내부에 있는 다른 메소드들 모두 파라미터들 중 하나는 UITableView이고, 이는 확실히 View의 일부입니다.
`tableView:cellForRowAtIndexPath:`  메소드에서는 UITableViewCell을 구성하고 생성하는것을 우리에게 요구합니다. 이것은 확실히 data source가 View layer에 속하는 것으로 볼 수 있습니다. (가령 MVC패턴을 사용할지라도)

요약하자면,

1. table view의 data source는 UI Code가 필요하다.

2. 그러므로, table view data source는 View layer에 속한다.
3. 그러므로, ViewModel은 table view의 data source가 될 수 없다.

그리고 기억해야할 것은 만약 class가 UI로 시작한다면 그것은 View에 포함됩니다.

출처: [https://roadfiresoftware.com/2015/07/why-not-make-the-viewmodel-the-table-views-data-source/](https://roadfiresoftware.com/2015/07/why-not-make-the-viewmodel-the-table-views-data-source/)

