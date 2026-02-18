
![[Pasted image 20241016175009.png]]


## Race conditions should check

- Check that you haven't used this code
- Apply the discount to the order total
- Updates to records in the database about whether the cupon was used or not


Race condition is basically when a website process a requests without the correct safeguards. In addition, it would look like the following: ![[Pasted image 20241016175707.png]]


And here is a **race window:** is basically that second, between a collision between two interactions. This can be seconds e.g (site decides if the action is allowed)

![[Pasted image 20241016175747.png]]


# Limit Overrun

E.g you've got a cupon, to a one-time discount. To apply this, the application might performs:

1. Check that you haven't already used this code.
2. Apply the discount to the order total.
3. Update the record in the database to reflect the fact that you've now used this code.

Trying with it twice should result the following:
![[Pasted image 20241020201802.png]]



But what if the 2 processes are running in the same time? You'll might be able to apply the same cupons twice: ![[Pasted image 20241020201947.png]]

## Detecting and Exploiting

The process of detecting and exploiting limit overrun race conditions is relatively simple. In high-level terms, all you need to do is:

1. Identify a single-use or rate-limited endpoint that has some kind of security impact or other useful purpose.
2. Issue multiple requests to this endpoint in quick succession to see if you can overrun this limit.


The **single-packet attack** enables you to _completely neutralize interference_ from network jitter by using a single TCP packet to complete 20-30 requests simultaneously.![[Pasted image 20241020202331.png]]
 to mitigate internal latency, this exploit's name is also known as **server-side jitter**

You can detect these kind of processes, with an inspiration from this logic:
![[Pasted image 20241107000922.png]]

If we can see that the server does some kind of "cupon apply check", that can be a sign, to try out our new vulnerability :D
- If you try to refresh the page, and try to remove then add again the cupon-code, it should say again "Cupon successfully applied"

### Sending Grouped Requests

You should check this site: https://portswigger.net/burp/documentation/desktop/tools/repeater/send-group#sending-requests-in-parallel


## Practical

Let's say we have an application. If we want to check if we can overrun the rate limit, we have to send that particular request, we want to reuse, and make them into one group:
![[Pasted image 20241020211952.png]]

You can **right click** on the `4` repeater process name, and select **Add tab to group**. Then create a group

If you want to send them all, you can select **single-packet attack**, which enables you to run it as a  parallel attack, using the request at the same time!
![[Pasted image 20241107001453.png]]


If we try it, we should see a bigger discount than the regular planned one:
![[Pasted image 20241020212625.png]]

If we add more, we should be able to use the cupon, as many times as we want
![[Pasted image 20241020222900.png]]

