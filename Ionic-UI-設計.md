<i>"部分"翻譯自Ionic文件</i>
<h2>讓我們開始UI的旅程</h2>
<strong>Ionic應用程序</strong>是由每個元件方塊所構成。<strong>元件</strong>可以快速地去建置應用程式介面。Ionic本身就又了些預設的介面讓你使用，包括模態，彈出<strong>訊息盒</strong>和<strong>Cards</strong>。雖然介面都是使用HTML與CSS構成，但是那些元件都是有Javascript。下面就有了範例，熟悉每個元件的長相，並了解如何使用每個UI元件。一旦你熟悉了基本知識，就可以開始製作您專屬的應用程式。
<h2>花啦！快顯選單...</h2>
有見過這種東西嗎?從應用程式突然跳出一個像選單的視窗，沒錯！這就是快顯選單。<br>
在Ionic也有這種功能，那要怎麼寫呢?
<pre>
import { ActionSheetController } from 'ionic-angular';

export class MyPage {
  constructor(public actionSheetCtrl: ActionSheetController) {
  }

  presentActionSheet() {//啟用快顯選單
    let actionSheet = this.actionSheetCtrl.create({  //創建快顯選單物件
      title: 'Modify your album',  //它的標題是甚麼?
      buttons: [  //這個選單的選項按鈕
        {
          text: 'Destructive',   //選項文字
          role: 'destructive',   //ROLE
          handler: () => {       //當按下選項的觸發
            console.log('Destructive clicked');
          }
        },{
          text: 'Archive',
          handler: () => {
            console.log('Archive clicked');
          }
        },{
          text: 'Cancel',
          role: 'cancel',
          handler: () => {
            console.log('Cancel clicked');
          }
        }
      ]
    });
    actionSheet.present();
  }
}
</pre>

<h2>警告：錯誤！</h2>
有玩過Javascript的都知道，剛開始學Javascript的時候都會遇到alert，從瀏覽器跳出的小提醒視窗，Ionic就呈現了這項功能<br>
因為alert()在Ionic是呈現不出來的，所以要利用Ionic的API來呈現。(會比較複雜)

<h3>基本警報</h3>
<pre>
import { AlertController } from 'ionic-angular';

export class MyPage {
  constructor(public alertCtrl: AlertController) {
  }

  showAlert() {//觸發訊息盒
    let alert = this.alertCtrl.create({//創建一個視窗
      title: 'New Friend!',   //標題
      subTitle: 'Your friend, Obi wan Kenobi, just accepted your friend request!',  //內容文字
      buttons: ['OK']  //剩下的按鈕
    });
    alert.present();
  }
}
</pre>

林頡辰*著
尚未完成，稍後待續