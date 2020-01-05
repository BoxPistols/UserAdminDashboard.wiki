// https://www.json-generator.com/

```js
[
  '{{repeat(1, 20)}}',
  {
    _id: '{{objectId()}}',
    index: '{{index()}}',
    isActive: '{{bool()}}',
    picture: 'http://placehold.it/32x32',
    name: '{{firstName()}} {{surname()}}',
    company: '{{company().toUpperCase()}}',
    registered: '{{date(new Date(2020, 0, 1), new Date(), "YY-MM-dd")}}',
    tags: [
      '{{repeat(7)}}',
      '{{lorem(1, "words")}}'
    ],
    friends: [
      '{{repeat(3)}}',
      {
        id: '{{index()}}',
        name: '{{firstName()}} {{surname()}}'
      }
    ],
    statusWork: function (tags) {
      var status = ['日勤', '夜勤', '夜明', '午前', '午後', '時短', '緊急'];
      return status[tags.integer(0, fruits.length - 1)];
    }
  }
]
```