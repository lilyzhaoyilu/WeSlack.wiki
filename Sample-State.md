```JavaScript
{
entities: {
    users: {
    11: {
    id: 11,
    email:"bigbossu@qq.com"
    username: "bigbosssu",
    displayedName:"BigBoss",
    imgUrl: "./server default"
    },


    },
    channels: {
    1: {
    id: 1,
    channelName: "BayAreaCorgiGroup",
    member_id: 11,25,1,16,18,20
    }
    },
    channelmessages: {
    1: {
    id: 1,
    body: "Hi Everyone welcome to the group! Super happy to have you here!~",
    author_id: 11
    }},
    directmessages: {
    1: {
    id: 1,
    body: "I am hungry, can I have some treats",
    authorId: 25,
    receiverId: 11,
    },
    2: {
    id: 2,
    body: "but you just had food?",
    authorId: 11,
    receiverId: 25,
    },
    3: {
    id: 3,
    body: "woooof i am grooofwing!",
    authorId: 25,
    receiverId: 11,
    }
    },
    ui: {
    loading: true/false,
    modal: true/false
    },
    errors: {
    login: ["Invalid credientials"],
    channelmessages: ["message cannot be blank"],
    directmessages: ["message cannot be blank"],
    },
    session: { currentUserId: 11 }
}
```
