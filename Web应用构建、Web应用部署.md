一、Web应用构建
使用HTML编写界面
两个主页面：用户登录网站主页、管理员管理界面
客户打开网站连接到web服务器，然后给客户展示静态的页面，并提供基本的登陆、搜索服务。
用HTML编写登录界面：
<form action="http://www.baidu.com" method="get">
    <table>
         <tr>        
             <td>用户名：</td>
             <td> <!--<input type="text" name="userid" value="" placeholder="登录名"/>-->
                  <input type="text" name="user" value=""/>
             </td>     
         </tr>
         <tr>
             <td>密码：</td>
             <td><input type="password" name="pw" value="" />
             </td>
          </tr>
    </table>    
</form>
15个次页面：
用户登录网站主页：登录页面、注册页面、查询界面、购买界面、查看数码产品介绍界面、编辑个人资料界面、送数码产品界面、联系客服界面、关于我们界面。
管理员管理界面：登录界面、编辑个人资料界面、管理用户界面、添加/删除数码产品界面、更新数码产品介绍界面、修改商品界面信息界面。
注册按钮：
<tr>
     <td colspan="2">
         <input type="submit" value="注册" />
         <input type="image" src="HTML/1.gif" />
     </td>
</tr>
编辑个人资料界面：
<html>   
<head>
    <title>个人信息填写</title>  
 </head>  
<body> 
  <font size="5" face="楷体" color="black">
<center>个人信息填写</center>
</font>    
  <form method="post" action="2.asp"> 
  <table align="center" border="1" bordercolor="pink" width="50%"  cellpadding="1" cellspacing="0">  
<tr> 
     <td align=right>姓名:</td> 
     <td><input type="text"  name="XM"></td> 
</tr> 
<tr> 
     <td align="right">年龄:</td>       
<td> <select name="age"> <option calue="12-18" selected>12-18岁            <option calue="18-24">18-24岁
          <option calue="24以上">24岁以上</select>      
</td> 
     <td align=right> 性别:</td>  
     <td>
<input type="radio" name="gender" checked>男 
<input type="radio"  name="gender" >女</td> 
</tr> 
<tr> 
      <td colspan="3"><input type="text"></td> </tr> <tr> 
<tr> 
  <td  align="right">个人介绍:</td> 
  <td colspan="3"><textarea name="into" cols="60" rows="5"></textarea></td> </tr> <tr> 
<td colspan="4"> 
<center>
<input type="submit" name="B1" value="提交">&nbsp &nbsp &nbsp
<input type="reset" name="B2" value="重置">
</center>   
</td> 
</tr> 
</table>  
</form> 
</body> 
<html>
管理员登录界面：
 <head>
<meta http-equiv=”Content-Type” content=”text/html;charset=gb2312” />
<title>后台登录界面</title>
</head>
<body>
<form method=”post” action=”” class=”form”>
<table width=”280” border=”0” align=”center”>
<tr>
<div align=”right”>用户名：</div>
</td>
<label>
<input name=”name” type=”text” id=”name” maxlength=”10”/>
</label>
</tr>
<tr>
<label>
<div align=”center”>
<input type=”submit” name=”Submit” value=”提交”/>
</div>
</label>
</td>
</table>
</form>
</body>
</html>
二、Web应用部署
Eclipse自动部署项目到Tomcat的webapps下的有效方法：
使用Eclipse进行Web应用部署，因为它体积小，响应速度快，足以满足需求。
在Eclipse中，创建一个新的项目，点运行，可以在工作区下的.metadata.plugins org.eclipse.wst.server.coretmp1wtpwebapps自动生成login1，但是如果直接复制这个login1， 改名为login2，点击运行时将会提示找不到这个文件，因为不是创建的项目，不会部署在工作区下的.metadata.plugins org.eclipse.wst.server.coretmp1wtpwebapps里，所以最好能把项目自动部署到tomcat的 webapps目录下。
工具:tomcat，jdk
前提：环境搭建：Jdk1.6.0+Tomcat7.0+Eclipse 4.2.0
       安装路径：C:JavaJdk1.6.0
                 C:JavaJre1.6.0
                 C:\Program Files\Tomcat 7.0.11
                 E:workspace 我的Eclipse的工作台
                 E:Eclipse/Eclipse.exe  Eclipse所在目录
把项目打包成*.War文件。比如：在Eclipse里，先创建项目login1，然后复制login1并改名为login2，增加或者修改 login2里的类文件后，为了测试下能否实现某功能，就在login2项目上，选择"Export" , 导出为WAR文件，比如命名为login2.War，然后复制这个login2.WAR文件到C:Tomcat 7.0.11webapps下，停止Tomcat服务，重新启动Tomcat服务，login2.war会自动解压出一个文件夹login2，再打开http://127.0.0.1:8080/login2/index.jsp就可以访问了，测试能否实现某功能。这个方法的缺点是，如果需要修改源代码，必须重新打包修改后的war文件，复制到C:Tomcat 7.0.11webapps下并覆盖原来的login2.war，如果需要修改很多次，就需要覆盖很多次，无意义的工作很多，最好是Eclipse里每修改下 源代码，重启TOMCAT服务就可以加载新代码测试。
       