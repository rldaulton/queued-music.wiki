There are multiple spots where you will need to include your Stripe information, if desired. 

### Queue'd iPhone App 
* In the `AppDelegate.swift` file, you will need to [input your stripe keys and merchant id](https://github.com/rldaulton/queued-music/blob/7e2f3d31d9ca22871aaf541dd1d7a46cb36fa47b/QueuedMusic/QueuedMusic/AppDelegate.swift#L36).

### Queue'd iPad Admin App
* In the `AppDelegate.swift` file, you will also need to [input your stripe keys and merchant id](https://github.com/rldaulton/queued-music/blob/7e2f3d31d9ca22871aaf541dd1d7a46cb36fa47b/QueuedMusic-iPadAdmin/QueuedMusic-iPadAdmin/AppDelegate.swift#L37).

### Functions
* In the following functions, you will need to replace the templated code with your Stripe information as needed for a functional deployment:
  * [`accountBalance`](https://github.com/rldaulton/queued-music/blob/7e2f3d31d9ca22871aaf541dd1d7a46cb36fa47b/Microservices/accountBalance/index.js#L10)
  * [`createCustomer`](https://github.com/rldaulton/queued-music/blob/7e2f3d31d9ca22871aaf541dd1d7a46cb36fa47b/Microservices/createCustomer/index.js#L11)
  * [`createManagedCustomer`](https://github.com/rldaulton/queued-music/blob/7e2f3d31d9ca22871aaf541dd1d7a46cb36fa47b/Microservices/createManagedCustomer/index.js#L11)
  * [`escrowTransfers`](https://github.com/rldaulton/queued-music/blob/7e2f3d31d9ca22871aaf541dd1d7a46cb36fa47b/Microservices/escrowTransfers/index.js#L12)
  * [`initiateCharge`](https://github.com/rldaulton/queued-music/blob/7e2f3d31d9ca22871aaf541dd1d7a46cb36fa47b/Microservices/initiateCharge/index.js#L15)
  * [`retrieveManaged`](https://github.com/rldaulton/queued-music/blob/7e2f3d31d9ca22871aaf541dd1d7a46cb36fa47b/Microservices/retrieveManaged/index.js#L5)
  * [`updatePaymentSource`](https://github.com/rldaulton/queued-music/blob/7e2f3d31d9ca22871aaf541dd1d7a46cb36fa47b/Microservices/updatePaymentSource/index.js#L4)
