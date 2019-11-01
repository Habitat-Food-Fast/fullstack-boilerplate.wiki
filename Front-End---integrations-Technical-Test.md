# [Habitat Logistics](https://tryhabitat.com) - Technical test (front-end + integrations)

This is a full stack technical test we use as part of the hiring process at Habitat Logistics - it should take somewhere between 6-8 hours depending on your choice of stack and overall experience.

## Summary

A core part of our business is the ability to efficiently route our runners between restaurant pickups and customer deliveries, including 'batched' orders (runner has 2+ orders in their queue simultaneously). Dispatchers being able to visualize a runner's route is crucial to a smooth operation.

The goal of this challenge is to build a small app, with the frameworks/tools of your choice, to enter and visualize a route

The app will have two different components:
- **TaskEnter** - Address input using [Google's Places Autocomplete widget](https://developers.google.com/maps/documentation/javascript/places-autocomplete). Task should be able to be marked as a pickup or dropoff, and submitted to **TaskList**
- **TaskList** - Ordered set of tasks that can be resorted (Pickup=>Dropoff=>Pickup=>Dropoff to Pickup=>Pickup=>Dropoff=>Dropoff)
- **TaskMap** - Display Pickup and Dropoff markers in order, with route in between, using this [example](https://developers.google.com/maps/documentation/javascript/directions) + the additional parameters of Google's [DirectionService API](https://developers.google.com/maps/documentation/javascript/directions#DirectionsRequests) for waypoints.

Show us what you can do in 8 hours top :)

To give you an idea, here what **TaskList** and **TaskMap** look like on our dispatch platform. For the task list implementation, it's unnecessary to have any runner or restaurant information as depicted below.

![app](https://habitat-delivery-receipts.s3.amazonaws.com/Screen%20Shot%202019-11-01%20at%204.46.56%20PM.png?response-content-disposition=inline&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLWVhc3QtMSJIMEYCIQDYXQ6RBaI0DEVbbJTBgFS1%2BNhZUuHMvR4m6dGh9HHT3wIhAOvdN1vfGs5Rp2nsKTlMXlQAt0FWa0dtqep547KZFVU5KrkBCPb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQARoMNTYxNzk4OTUwNDY4Igz6h5Szl1MaQS4XydAqjQHUKpgmSN7lKpOSV4hkY0qdsO%2FH4rLBPAianMN5Ni7DN7JjZhkQcI6hPNxXfJGeCFWf5JyhqfMAbtUakOByjO43rux6mn9ypdJh8YD3lRexlU1e%2BJu0WT7snyPLxDZPPCxsYeMFwh83VwSZclk2G8tBsa%2F8bZxl6j848Uc%2BnItKbVvAtGyIbCCZSG3R4kAwj63x7QU6oAKyIdikpH8xF9kG0%2FBx%2BHcpkAnCoBv15PiyhjVQeoxuURRt85Yuid8RF%2FIqAs1ZJubxMVzB2XfR6qvCqiEjClDEI%2FJkGbLuu4NiznLV9PH8EKaNH4BfvC2%2BBYPyhSJ%2Fx8z86K0Ymw6nO1sNkUepY4XoVSpWHKWdbZHmk5sfHtKrqkW9mcj2WxRHQ8y9SUfHJXXQfh4%2BlGGgtZ5wllGZPLsd1lnBEitQtB6GchT1K9Ah64gLR5kjuAnJz%2Bjj2B%2BWEFWIINr3SSDJekgYikXXJmgyZ1wn%2BiFM0imq7KLKFdqWwoFdnkIryzQFySeeUyB2yN0iKsK8HEovEKlng6V%2BsvDV5ZcInpqrdG4jI0ype9WZvwoBEJsucEpXwowQ%2FXRcv1U%3D&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20191101T204953Z&X-Amz-SignedHeaders=host&X-Amz-Expires=300&X-Amz-Credential=ASIAYFTOTVZCGBCM3FZ4%2F20191101%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=79e6d121a51427d6a5caafbb7c3d5555c65c238e58043b273a272caa4dc2922e)

![app](https://habitat-delivery-receipts.s3.amazonaws.com/Screen%20Shot%202019-11-01%20at%204.47.20%20PM.png?response-content-disposition=inline&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEO3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLWVhc3QtMSJIMEYCIQDYXQ6RBaI0DEVbbJTBgFS1%2BNhZUuHMvR4m6dGh9HHT3wIhAOvdN1vfGs5Rp2nsKTlMXlQAt0FWa0dtqep547KZFVU5KrkBCPb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQARoMNTYxNzk4OTUwNDY4Igz6h5Szl1MaQS4XydAqjQHUKpgmSN7lKpOSV4hkY0qdsO%2FH4rLBPAianMN5Ni7DN7JjZhkQcI6hPNxXfJGeCFWf5JyhqfMAbtUakOByjO43rux6mn9ypdJh8YD3lRexlU1e%2BJu0WT7snyPLxDZPPCxsYeMFwh83VwSZclk2G8tBsa%2F8bZxl6j848Uc%2BnItKbVvAtGyIbCCZSG3R4kAwj63x7QU6oAKyIdikpH8xF9kG0%2FBx%2BHcpkAnCoBv15PiyhjVQeoxuURRt85Yuid8RF%2FIqAs1ZJubxMVzB2XfR6qvCqiEjClDEI%2FJkGbLuu4NiznLV9PH8EKaNH4BfvC2%2BBYPyhSJ%2Fx8z86K0Ymw6nO1sNkUepY4XoVSpWHKWdbZHmk5sfHtKrqkW9mcj2WxRHQ8y9SUfHJXXQfh4%2BlGGgtZ5wllGZPLsd1lnBEitQtB6GchT1K9Ah64gLR5kjuAnJz%2Bjj2B%2BWEFWIINr3SSDJekgYikXXJmgyZ1wn%2BiFM0imq7KLKFdqWwoFdnkIryzQFySeeUyB2yN0iKsK8HEovEKlng6V%2BsvDV5ZcInpqrdG4jI0ype9WZvwoBEJsucEpXwowQ%2FXRcv1U%3D&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20191101T205028Z&X-Amz-SignedHeaders=host&X-Amz-Expires=300&X-Amz-Credential=ASIAYFTOTVZCGBCM3FZ4%2F20191101%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=50e56a00a0139e94f88b84b3ab74eb027a9a63a767f1a34916d4390c9693cc4e)
