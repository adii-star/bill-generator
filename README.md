# bill-generator
c program to generate an electricity bill
#include <stdio.h>
int main() {
	int cust_id, product_code, quantity;
	char name[50];
	float price, total;
	printf("Enter Customer ID: ");
	scanf("%d", &cust_id);
	printf("Enter Customer Name: ");
	scanf("%s", name);
	printf("\n---- Product Menu ----\n");
	printf("1. Face Cream - Rs.120\n");
	printf("2. Perfume	- Rs.250\n");
	printf("3. Lipstick   - Rs.180\n");
	printf("4. Shampoo	- Rs.150\n");
	printf("\nEnter Product Code (1-4): ");
	scanf("%d", &product_code);
	printf("Enter Quantity: ");
	scanf("%d", &quantity);
	switch(product_code) {
    	case 1: price = 120; break;
    	case 2: price = 250; break;
    	case 3: price = 180; break;
    	case 4: price = 150; break;
    	default:
        	printf("Invalid product code!\n");
        	return 0;
	}
	total = price * quantity;
	printf("\n------- BILL DETAILS -------\n");
	printf("Customer ID   : %d\n", cust_id);
	printf("Customer Name : %s\n", name);
	printf("Product Code  : %d\n", product_code);
	printf("Quantity  	: %d\n", quantity);
	printf("Price per Unit: %.2f\n", price);
    printf("-----------------------------\n");
	printf("Total Amount  : Rs. %.2f\n", total);
	printf("-----------------------------\n");
	return 0;
}
