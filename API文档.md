
## 登录
#### 请求：/m/login    **POST**
|  字段   |  类型   |  备注   |
| --- | --- | --- | 
|   username  |   string  |   用户名  |
|   passwd  |  string   |  md5(密码)   |

#### 返回JSON
|  字段   |  类型   |  备注   |
| --- | --- | --- | 
|   status  |   string  |   状态，0成功，失败是其他  |
|   msg  |  string   |  成功则为token，失败则为提示信息   |

## 注册
#### 请求：/m/register    **POST**
|  字段   |  类型   |  备注   |
| --- | --- | --- | 
|   username  |   string  |   用户名  |
|   passwd  |  string   |  md5(密码)   |
|   phone  |  string   |  手机号   |
#### 返回JSON
|  字段   |  类型   |  备注   |
| --- | --- | --- | 
|   status  |   string  |   状态，0成功，失败是其他  |
|   msg  |  string   |  提示信息   |

## 获取用户
#### 请求：/m/personInfo/userInfo   **GET**
|  字段   |  类型   |  备注   |
| --- | --- | --- | 
|   token  |   string  |   用户登陆后获得的token  |
#### 返回JSON
|  字段   |  类型   |  备注   |
| --- | --- | --- | 
|   username  |   string  |   用户名  |
|   phone  |  string   |  手机号   |
|   gender  |  int   |  性别，1为男，0为女   |
|   avatar  |  string   |  用户头像url   |


## 获取当前预约
#### 请求：/m/current_reserve **GET**
|  字段   |  类型   |  备注   |
| --- | --- | --- | 
|   token  |   string  |   用户登录后获取的token  |

#### 返回（JSON数组）
|  字段   |  类型   |  备注   |
| --- | --- | --- | 
|   time  |   long  |   预约结束时间  |
|   park  |  string   |  预约的车位（一个）   |
|   id  |  string   |  预约id   |
|   fee  |  int   |  费用   |

## 获取历史预约
#### 请求：/m/old_reserve **GET**
|  字段   |  类型   |  备注   |
| --- | --- | --- | 
|   token  |   string  |   用户登录后获取的token  |

#### 返回（JSON数组）
|  字段   |  类型   |  备注   |
| --- | --- | --- | 
|   time  |   long  |   预约结束时间  |
|   park  |  string   |  预约的车位（一个）   |
|   id  |  string   |  预约id   |
|   fee  |  int   |  费用   |

## 发起预约
#### 请求：/m/reserve   **POST**
|  字段   |  类型   |  备注   |
| --- | --- | --- | 
|   time  |   long  |   预约结束时间  |
|   parks  |  string   |  预约的车位,多个车位用逗号分隔   |
|   token  |  string   |  用户登录获得的token   |
|   fee  |  int   |  费用   |

#### 返回JSON
|  字段   |  类型   |  备注   |
| --- | --- | --- | 
|   status  |   string  |   状态，0成功，失败是其他  |
|   msg  |  string   |  提示信息   |

## 获取停车场信息
#### 请求：/m/parkinfo      **GET**
|  字段   |  类型   |  备注   |
| --- | --- | --- | 
#### 返回：从当前开始到预约结束时间为止可用的车位
|  字段   |  类型   |  备注   |
| --- | --- | --- | 
|   name  |  string   |  停车场名称   |
|   parks  |  string   |  可预约的车位,多个车位用逗号分隔   |

## 取消订单
#### 请求：/m/current_reserve/cancel  **GET**
|  字段   |  类型   |  备注   |
| --- | --- | --- | 
|   id  |  string   |  预约id   |
|   token  |  string   |  用户token   |
#### 返回JSON
|  字段   |  类型   |  备注   |
| --- | --- | --- | 
|   status  |   string  |   状态，0成功，失败是其他  |
|   msg  |  string   |  提示信息   |
## 订单延期
#### 请求：/m/current_reserve/delay    **GET**
|  字段   |  类型   |  备注   |
| --- | --- | --- | 
|   id  |  string   |  预约id   |
|   time  |  long   |  新的结束时间   |
|   fee  |  int   |  新增的费用   |
|   token  |  string   |  用户token   |

## 订单是否有效
#### 请求：/m/reserve_avaliable    **GET**
|  字段   |  类型   |  备注   |
| --- | --- | --- | 
|   id  |  string   |  预约id   |

#### 返回string
"1" 有效
"0" 无效
