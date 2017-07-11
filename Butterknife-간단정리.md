멤버변수 쓰는 자리에
<br>@BindView 
<br>@BindView(R.id.lv_data_control) ListView mDataControlListView;

<br>@BindString
<br>@BindString(R.string.datacontrol_menu_1) String menu1; 

<br>@Onclick
<br>@OnClick(R.id.Txt_Market_Best) void Txt_Market_Best(){     ToastHelper.toast(getContext(), "best");}

로 정의?해줄 것을 다 정의 해준 후,


-Activity에서 쓸 경우
Oncreate,setcontentview 바로 밑에다가
ButterKnife.bind(this); 
-Fragment에서 쓸 경우
Oncreateview의 inflate바로 밑에다가 
ButterKnife.bind(this, view); 

을 선언하면 됩니다!!

conshop의 MarketMenuActivity, 
datacontrol의 DataControlFragment  
를 보시면 이해하기가 편할거라 생각됩니다!!