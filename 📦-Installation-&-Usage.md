
# 1. `npm install yon-yon-virtual-keyboard --save`

# 2.  adding yon-yon-virtual packaged in app module and import him:

`import { VirtualKeyboardModule } from 'yon-yon-virtual-keyboard';`

`@NgModule({`
  `declarations: [ ... ],`
  `imports: [`
    `CommonModule,`
    `VirtualKeyboardModule`
  `]`
`})`
`export class AppModule { }`

# 3. Adding 'lib-VirtualKeyboard' element right to html code: 

`<p>We don't use with any validate and accept</p>`

`<lib-VirtualKeyboard [language]="'en'"></lib-VirtualKeyboard>`

`<p>We use with validate and accept</p>`

`<lib-VirtualKeyboard [language]="'he'" [validateCallBack]="validate" [acceptCallBack]="accept"></lib-VirtualKeyboard>`

`<p>We use with validateNumber and accept</p>`

`<lib-VirtualKeyboard [language]="'he'" [validateCallBack]="validateNumber" [acceptCallBack]="accept"></lib-VirtualKeyboard>`

`<p>With numeric</p>`

`<lib-VirtualKeyboard [language]="'num'" [validateCallBack]="validateNumber" [acceptCallBack]="accept"></lib-VirtualKeyboard>`

`<p>Custom Virtual Keyboard</p>`

`<lib-VirtualKeyboard [keyboardLayout]="custom_Keyboard"></lib-VirtualKeyboard>`

`<p>emoticons virtual keyboard</p>`

`<lib-VirtualKeyboard [language]="'emo'"></lib-VirtualKeyboard>`

