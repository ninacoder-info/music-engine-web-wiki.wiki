PayStack is a ThirdParty payment, so you have to configure it manually.

Register an account on paystack.com, create you app and get secret key (you only need secret key).

Open config/payment.php

Add this array at to the end of the file (in array)

    'gateway' => [
        
        'paystack' => [
            'name' => 'PayStack',
            'color' => '#fff',
            'secret_key' => 'sk_test_a98b5265de9738a9d7db3928ba9dceb6fd4add01',
            'purchaseLink' => 'frontend.paystack.purchase.authorization',
            'subscriptionLink' => 'frontend.paystack.subscription.authorization',
            'buttonColor' => '#03c3f7',
            'buttonIcon' => '<svg width="24px" height="24px" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 28 28"><defs></defs><g clip-path="url(#clip0)"><path d="M22.32 2.663H1.306C.594 2.663 0 3.263 0 3.985v2.37c0 .74.594 1.324 1.307 1.324h21.012c.73 0 1.307-.602 1.324-1.323V4.002c0-.738-.594-1.34-1.323-1.34zm0 13.192H1.306a1.3 1.3 0 00-.924.388 1.33 1.33 0 00-.383.935v2.37c0 .74.594 1.323 1.307 1.323h21.012c.73 0 1.307-.584 1.324-1.322v-2.371c0-.739-.594-1.323-1.323-1.323zm-9.183 6.58H1.307c-.347 0-.68.139-.924.387a1.33 1.33 0 00-.383.935v2.37c0 .74.594 1.323 1.307 1.323H13.12c.73 0 1.307-.6 1.307-1.322v-2.371a1.29 1.29 0 00-1.29-1.323zM23.643 9.258H1.307c-.347 0-.68.14-.924.387a1.33 1.33 0 00-.383.936v2.37c0 .739.594 1.323 1.307 1.323h22.32c.73 0 1.306-.601 1.306-1.323v-2.37a1.301 1.301 0 00-1.29-1.323z" fill="white"></path></g><defs><clipPath id="clip0"><path fill="#fff" d="M0 0h157v28H0z"></path></clipPath></defs></svg>',
        ]
        
    ]


Your file should look like this

<img width="851" alt="Screen Shot 2021-03-18 at 22 10 08" src="https://user-images.githubusercontent.com/63708869/111649196-bae34480-8836-11eb-97a9-cc216da73df8.png">

