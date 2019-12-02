Welcome to the ApplePay wiki!

merchantID -- уникальный идентификатор приложения в платежной системе Apple. Выглядит следующим образом "merchant.(applicationId)"

Payment Processing Certificate -- сертификат позволяет идентифицировать лица участвующие в транзакции, так как содержит аналог подписей сторон. Шифрование транзакции происходит с помощью открытого ключа. Данный алгоритм шифрования односторонний, он предполагает что шифровка и расшифровка сообщений происходит с применением разных ключей. В данным случае Apple шифрует payment data с помощью открытого ключа шифрования, payment service provider использует закрытый ключ для расшифровки переданных данных, необходимых для обработки платежа.
Кнопка для произведения оплаты в приложении всегда должна быть стандартной по описанию гайдлайнов Apple.
Для отрисовки в приложении самой кнопки, по нажатию на которую будет производится оплата, должен использовать стандартный элемент из PassKit -- PKPaymentButton
При вызове плашки с Apple Pay PassKit проверяет есть ли привязанные карты в app wallet и поддерживает ли телефон данный вид оплаты, и автоматически обрабатывает полученный результат

class PKPaymentRequest -- используется для заполнения и энкапсуляции всех данных, необходимых для платежа. Включая merchant вид товара, стоимость, методы оплаты, колличество товара, возможные используемые карты и т.д.

PKPaymentAuthorizationViewController -- вызывает стандартный поп-ап. Часть действий происходящих в делегате можно обработать(реализовав делегат PKPaymentAuthorizationViewControllerDelegate) нажатие на клавишу, изменение жизненного стейта окна.
Баг с блокированием приложения после закрытия окна с оплатой реешается так - 
(void)paymentAuthorizationViewControllerDidFinish:(PKPaymentAuthorizationViewController *)controller {
    NSLog(@"finish");
    [controller dismissViewControllerAnimated:controller completion:NULL];
}


AppleProvider — Любой официально рекомендованный сервис по обработке платежей через Apple Pay в регионе, например сер или Тинькофф

Этапы — Задать желаемый список доступных типов карт.  И проверка может ли устройство производить такого прода платежи

let paymentNetworks = [PKPaymentNetworkAmex, PKPaymentNetworkMasterCard, PKPaymentNetworkVisa]
if PKPaymentAuthorizationViewController.canMakePaymentsUsingNetworks(paymentNetworks) {
    // Pay is available!
} else {
    // Show your own credit card form.
}


Build PaymentRequest, например

let request = PKPaymentRequest()
request.supportedNetworks = paymentNetworks
request.countryCode = "US"
request.currencyCode = "USD"
request.merchantIdentifier = "Replace me with your Apple Merchant ID"
request.merchantCapabilities = .Capability3DS

Потом создать объекты типа PKPaymentSummaryItem — они служат для описания покупаемых товаров

let wax = PKPaymentSummaryItem(label: "Mustache Wax", amount: NSDecimalNumber(string: "10.00"))
let discount = PKPaymentSummaryItem(label: "Discount", amount: NSDecimalNumber(string: "-1.00"))

let totalAmount = wax.amount.decimalNumberByAdding(discount.amount)
                            .decimalNumberByAdding(shipping.amount)
let total = PKPaymentSummaryItem(label: "NSHipster", amount: totalAmount)

request.paymentSummaryItems = [wax, discount, shipping, total]

В качестве товара помимо собственно товаров также могут быть вписаны дополнительные услуги(например стоимость доставки) или скидки(т.е. Могут быть товары с отрицательной ценой), но общая сумма заказа должна быть больше нуля


Полученные данные собираются и презентяться на vc 

let viewController = PKPaymentAuthorizationViewController(paymentRequest: request)
viewController.delegate = self
presentViewController(viewController, animated: true, completion: nil)

Тайм лайн покупки через Apple Pay можно описать:

Build request
Present PKPaymentAuthorizationViewController
Юзер подтверждает оплату
Кнопка превращает в спиннер
Вызывается paymentAuthorizationViewController:didAuthorizePayment:completion: , который выполняется асинхронно, внутри этого метода необходимо совершить связь с сервером, запрос, совершение оплаты.	
После этого в комплитион обработать результат запроса 
После этого вызывается метод didFinish

В стандартном pop-up`e от Apple Pay можно задать место куда доставить товар, если это необходимо. Задание места программируется в отдельном месте делегата  paymentAuthorizationViewController:didSelectShippingMethod:completion: 
И позже стоимость доставки, да и сама доставка как она есть, добавляется в условную корзину как отдельный товар. Это PKShippingMethod который является наследником класса PKPaymentSummaryItem. Там можно задать стоимость и тип доставки. Имеется возможность как предоставить пользователю фиксированный список с локацияму, куда возможно доставить. Так и динамически вычислять стоимость на основе введенных пользователем данных при помощи задания requiredShippingAddressFields параметра в PKPaymentRequest. В итоге полученный адрес сохраняется и его потом можно выбирать из списка(как выбирать из списка раннее веденных карт) Смену выбора адреса можно обработать делегатом, в методе 
paymentAuthorizationViewController:didSelectShippingAddress:completion: в нем расчитывается стоимость доставки и после рассчитанные параметры отправляются калбэк-параметрами в данном методе 

второй вариант описания оплаты через Apple Pay:
Пользователь в мобильном приложении выбирает вариант оплаты с помощью Apple Pay.
Сведения о платеже направляются на обработку в систему Apple Pay.
Для обработки данных о платеже в системе Apple Pay создаётся объект PKPaymentToken Object, который содержит свойство paymentData (здесь и далее см. документацию Apple Pay).
ApplyPay направляет продавцу (мобильному приложению) ответ.
Продавец извлекает из полученного объекта PKPaymentToken Object свойство paymentData и кодирует его содержимое в Base
Продавец создаёт запрос на оплату, содержащий в том числе свойство paymentData, полученное из ответа системы Apple Pay и закодированное в Base64, и отправляет его на обработку в платёжный шлюз
Платёжная система РБС обрабатывает запрос.
Платёжная система РБС и возвращает ответ с результатом.
Мобильное приложение отображает пользователю результат оплаты.
Payment token кодируется из payment request, который создается на клиенте
Payment data token содержит закодированную информацию о транзакции, имеет структуру пакета

Состоит из data, header, signature, version.


PKPaymentSummaryItemTypePending -- A summary item representing an estimated or unknown cost.
PKPaymentSummaryItemTypeFinal -- A summary item representing the known, final cost.
canMakePaymentsUsingNetworks -- Returns whether the user can make payments through the specified network.
User may not be able to make payments for a variety of reasons. For example, this functionality may not be supported by their hardware, or it may be restricted by parental controls.

If there are no configured payment cards, this method always returns NO.
canMakePaymentsMethod -- Отображает, поддерживает ли устройство данный вид оплаты. В случае, если этот метод возвращает false имеет смысл скрыть кнопку applePay


If you do not know the actual cost when the payment is authorized (for example, a taxi fare), make a subtotal summary item using the PKPaymentSummaryItemTypePending type and a 0.0 amount. For the grand total, use a positive non-zero amount and the PKPaymentSummaryItemTypePending type. The system then shows the cost as pending without a numeric amount.
PKPaymentSummaryItem который отображает скидку имеет отрицательную цену 
Финальная стоимость должна быть положительна и больше нуля
В модальном окне apple pay можно запрашивать также данные о покупателя, адрес, телефон, email, задавать какие из полей будут обязательны для заполнения, какие нет. Передавать закешированные введенные ранее данные пользователя, для того, чтобы юзер мог в дальнейшем выбрать нужный адрес из списка. Также есть автоподстановка и возможность взятие телефона и электронной почты из контактов в телефоне.
Пример с описанными возможностями 
https://github.com/wangshunzi/ApplePayDemo

Метод didAuthorizePayment не будет вызывается на симуляторе. Оплату и на тесте и на проде можно тестировать только на рельном устройстве

 