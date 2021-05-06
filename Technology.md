## Deep Learning
### Google Teachable Machine
<kbd><img src="https://user-images.githubusercontent.com/47638660/117343988-d9cd9100-aedf-11eb-8126-78c7189b529c.png" width="700px"></kbd>
- [Transfer learning](https://en.wikipedia.org/wiki/Transfer_learning): MoblieNet, [Fine tuning](https://en.wikipedia.org/wiki/Fine-tuning)

<kbd><img src="https://user-images.githubusercontent.com/47638660/117343995-db975480-aedf-11eb-95e6-0dc926960dc0.png" width="700px"></kbd>
- [Softmax activated layer](https://en.wikipedia.org/wiki/Softmax_function)

## Data cleansing
<kbd><img src="https://user-images.githubusercontent.com/47638660/117344792-c242d800-aee0-11eb-9b93-98a9271ac1b0.png" width="700px"></kbd>
- [Data cleansing](https://en.wikipedia.org/wiki/Data_cleansing) during [web crawling](https://en.wikipedia.org/wiki/Web_crawler)

## Accuracy Improvement Strategy
<kbd><img src="https://user-images.githubusercontent.com/47638660/117344965-f918ee00-aee0-11eb-9120-e5318e707138.png" width="700px"></kbd>
- Background work doesn’t improve accuracy

<kbd><img src="https://user-images.githubusercontent.com/47638660/117345055-1483f900-aee1-11eb-94de-22937ca1a28c.png" width="700px"></kbd>
- Second [data cleansing](https://en.wikipedia.org/wiki/Data_cleansing): Use only whole front face image and big enough to use

<kbd><img src="https://user-images.githubusercontent.com/47638660/117345209-3c735c80-aee1-11eb-9cea-7add02fb1e26.png" width="700px"></kbd>
- Report at [Facial Attractiveness Classification using Deep Learning](https://www.researchgate.net/profile/Suharjito-Suharjito/publication/330796463_Facial_Attractiveness_Classification_using_Deep_Learning/links/5d287f91a6fdcc2462d77af1/Facial-Attractiveness-Classification-using-Deep-Learning.pdf): proceed with Loose crop to improve accuracy



## Framework

### Server
   - [Express](https://expressjs.com/): Server construction
   - [helmet](https://github.com/helmetjs/helmet): Improved security
   - [dotenv](https://www.npmjs.com/package/dotenv): Environment variable setting(security)

### Sign up / Log in
   - [Cookieparser](https://www.npmjs.com/package/cookie-parser): Save user information (cookies)
   - [Express-session](https://www.npmjs.com/package/express-session): User information (session) storage and management
   - [passport](http://www.passportjs.org/): user authentication

### Model   
   - [MongoDB](https://www.mongodb.com/): Database
   - [Amazon S3](https://aws.amazon.com/ko/s3/): Store image
   - [mongoose](https://mongoosejs.com/): convert DB to JavaScript object
   - [MongoAtlas](https://www.mongodb.com/cloud/atlas): Store database in the cloud

### Web view    
   - [pug](https://pugjs.org/api/getting-started.html): improved reusability of html code

### Controller
   - [bodyparser](https://www.npmjs.com/package/body-parser): conveniently extract POST request
   - [Google teachable machine](https://teachablemachine.withgoogle.com/): deep learning model

### Development   
   - [morgan](https://www.npmjs.com/package/morgan): print log message
   - [babel](https://babeljs.io/): compatibility (formerly converted to JavaScript code)
   - [webpack](https://webpack.js.org/): compatibility (formerly JavaScript, converted to css code)
   - [eslint](https://eslint.org/): syntax error checking
   - [nodemon](https://www.npmjs.com/package/nodemon): automatic server restart when changing files