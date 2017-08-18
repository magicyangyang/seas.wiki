1已发送列表
礼物直送活动，礼物已发送列表接口
活动固定红包渠道标识如：
Aug_18_5k
Aug_36_10k
Aug_88_20k
Aug_10_3k
Aug_118_25k
Aug_28_8k
 
路径
dev: https://api.e.souyidai.com/activity/gift/sentlist
nrc: https://events.souyidai.com/activity/gift/sentlist
请求方式
 Post, Get
输入参数
参数名称	是否必选	参数类型	参数说明
channels
否（不填时候从bs获取）	String	用户当前渠道标识,逗号隔开，例如：Aug_18_5k,Aug_36_10k,Aug_88_20k,Aug_10_3k,Aug_118_25k,Aug_28_8k
 


 
输出数据 json格式

{
    "errorCode": 1,
    "errorMessage": "系统繁忙，请稍后再试"
}

{
    "data": [
        {
            "Aug_18_5k":0
        },
        {
            "Aug_36_10k":0
        },
        {
            "Aug_88_20k":1
        }
    ],
    "errorCode": 0
}



2发送红包
礼物直送活动，礼物发送接口
 
路径
dev: https://api.e.souyidai.com/activity/gift/send
nrc: https://events.souyidai.com/activity/gift/send
请求方式
 Post, Get
输入参数
参数名称	是否必选	参数类型	参数说明
channel
是	String	用户当前渠道标识，例如：Aug_18_5k
 


 
输出数据 json格式

{
    "errorCode": 1,
    "errorMessage": "您已经参加过此活动"
}

{
    "data": "赠送成功",
    "errorCode": 0
}
3发送激活码
九宫格等需要激活码的活动，礼物发送接口
 
路径
dev: https://api.e.souyidai.com/activity/code/send
nrc: https://events.souyidai.com/activity/code/send
请求方式
 Post, Get
输入参数
参数名称	是否必选	参数类型	参数说明
channel
否	String	（预留字段-以后活动用，九宫格活动无需添加）用户当前渠道标识，例如：Aug_18_5k
openId
是	String	
 微信公众号返回的用户openId
输出参数
参数名称	是否必返	参数类型	参数说明
code
是	String	用户获取到的激活码
couponAmount
是	int	用户获取到的红包额度
havefun	是	int	用户是否已经玩过0是未玩过，1是玩过

输出数据 json格式

{
    "errorCode": 1,
    "errorMessage": "您已经参加过此活动"
}

{
    "data": {
    "couponAmount":10,
    "code":"JEITK39JSL",
    "havefun":1
    },
    "errorCode": 0
}

4发送微信用户信息
九宫格等需要得知微信用户信息，因此增加此接口实现
 
路径
dev: https://api.e.souyidai.com/activity/code/wechatuser
nrc: https://events.souyidai.com/activity/code/wechatuser

请求方式
 Post, Get
输入参数
参数名称	是否必选	参数类型	参数说明
userjson
是	String	用户微信信息json字符串
 


 
输出参数
参数名称	是否必返	参数类型	参数说明





输出数据 json格式

{
    "errorCode": 1,
    "errorMessage": "数据不正确,不能解析出对应的user信息"
}
成功后会直接返回当前数据id
{
    "data": "234",
    "errorCode": 0
}
