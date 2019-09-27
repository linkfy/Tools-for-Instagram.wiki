```javascript

//Reply DM to userId
//When it is not in our inbox
(async () => {
    console.log("\n -- Reply DM --\n".bold.underline);
    let ig = await login();
    let sendDm = await replyDirectMessage(ig,{ userId : "5764800880" }, "yay!");
    console.log(sendDm)
    console.log("\nProcess done!\n".green);
})();

 
 

//Reply DM to threadId
//When it's in our inbox
(async () => {
    console.log("\n -- Reply DM --\n".bold.underline);
    let ig = await login();
    let inbox = await getInbox(ig);
    let sendDm = await replyDirectMessage(ig,{ threadId : inbox[0].threadId }, "yay!");
    console.log(sendDm)
    console.log("\nProcess done!\n".green);
})();
 

//INBOX
(async () => {
    console.log("\n -- Get Inbox --\n".bold.underline);
    let ig = await login();
    let inbox = await getInbox(ig);
    console.log(inbox)
    console.log("\nProcess done!\n".green);
})();

 

//DECLINE INBOX
(async () => {
    console.log("\n -- decline Inbox Pending --\n".bold.underline);
    let ig = await login();
    let decline = await declineInboxPending(ig,"340282366841710300949128144070653721207");
    console.log(decline)
    console.log("\nProcess done!\n".green);
   
})();

 

//APROVE INBOX
(async () => {
    console.log("\n -- Approve Inbox Pending --\n".bold.underline);
    let ig = await login();
    let approve = await approveInboxPending(ig,"340282366841710300949128144070653721207");
    console.log(approve)
    console.log("\nProcess done!\n".green);
   
})();

 
 

//INBOX Pending
(async () => {
    console.log("\n -- Get Inbox Pending --\n".bold.underline);
    let ig = await login();
    let pendingInbox = await getInboxPending(ig);
    console.log(pendingInbox)
    console.log("\nProcess done!\n".green);  
})();

```