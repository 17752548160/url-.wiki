Welcome to the url- wiki!
url传递参数
定义传递参数的方法
function getQueryString(name) {
    var reg = new RegExp("(^|&)" + name + "=([^&]*)(&|$)", "i");
    var r = window.location.search.substr(1).match(reg);
    if (r != null) return unescape(r[2]); return "";
}
//定义的方法传递参数，在开始的时候调用就可以了
function LoadexternalData() {

    var vencode = getQueryString("vencode");//定义的变量
    var itemNo = getQueryString("itemNo");
    var poNo = getQueryString("poNo");
    var startDate = getQueryString("startDate");
    var endDate = getQueryString("endDate");

    LoadData(vencode, startDate, endDate, itemNo, poNo);//调用的其他函数把参数传进去


}