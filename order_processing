from typing import Any, Dict, Iterable, List, Tuple


DEFAULT_CURRENCY = "USD"
TAX_RATE = 0.21

COUPON_SAVE10 = "SAVE10"
COUPON_SAVE20 = "SAVE20"
COUPON_VIP = "VIP"

SAVE20_DISCOUNT_STANDARD = 0.20
SAVE20_DISCOUNT_FALLBACK = 0.05
SAVE20_SUBTOTAL_THRESHOLD = 200

VIP_DISCOUNT_STANDARD = 50
VIP_LOW_SUBTOTAL_THRESHOLD = 100
VIP_LOW_SUBTOTAL_DISCOUNT = 10


def parse_request(request: Dict[str, Any]) -> Tuple[Any, Any, Any, Any]:
    user_id = request.get("user_id")
    items = request.get("items")
    coupon = request.get("coupon")
    currency = request.get("currency")
    return user_id, items, coupon, currency


def validate_basic_request(
    user_id: Any, items: Any, currency: Any
) -> Tuple[int, List[Dict[str, Any]], str]:
    if user_id is None:
        raise ValueError("user_id is required")
    if items is None:
        raise ValueError("items is required")

    if currency is None:
        currency = DEFAULT_CURRENCY

    if type(items) is not list:
        raise ValueError("items must be a list")
    if len(items) == 0:
        raise ValueError("items must not be empty")

    return user_id, items, currency


def validate_items(items: Iterable[Dict[str, Any]]) -> None:
    for it in items:
        if "price" not in it or "qty" not in it:
            raise ValueError("item must have price and qty")
        if it["price"] <= 0:
            raise ValueError("price must be positive")
        if it["qty"] <= 0:
            raise ValueError("qty must be positive")


def calculate_subtotal(items: Iterable[Dict[str, Any]]) -> int:
    subtotal = 0
    for it in items:
        subtotal = subtotal + it["price"] * it["qty"]
    return subtotal


def calculate_discount(subtotal: int, coupon: Any) -> int:
    if coupon is None or coupon == "":
        return 0

    if coupon == COUPON_SAVE10:
        return int(subtotal * 0.10)

    if coupon == COUPON_SAVE20:
        if subtotal >= SAVE20_SUBTOTAL_THRESHOLD:
            return int(subtotal * SAVE20_DISCOUNT_STANDARD)
        return int(subtotal * SAVE20_DISCOUNT_FALLBACK)

    if coupon == COUPON_VIP:
        discount = VIP_DISCOUNT_STANDARD
        if subtotal < VIP_LOW_SUBTOTAL_THRESHOLD:
            discount = VIP_LOW_SUBTOTAL_DISCOUNT
        return discount

    raise ValueError("unknown coupon")


def calculate_tax(amount_after_discount: int) -> int:
    return int(amount_after_discount * TAX_RATE)


def generate_order_id(user_id: Any, items: List[Dict[str, Any]]) -> str:
    return str(user_id) + "-" + str(len(items)) + "-" + "X"


def build_response(
    order_id: str,
    user_id: Any,
    currency: str,
    subtotal: int,
    discount: int,
    tax: int,
    total: int,
    items_count: int,
) -> Dict[str, Any]:
    return {
        "order_id": order_id,
        "user_id": user_id,
        "currency": currency,
        "subtotal": subtotal,
        "discount": discount,
        "tax": tax,
        "total": total,
        "items_count": items_count,
    }


def process_checkout(request: Dict[str, Any]) -> Dict[str, Any]:
    user_id, items, coupon, currency = parse_request(request)

    user_id, items, currency = validate_basic_request(user_id, items, currency)
    validate_items(items)

    subtotal = calculate_subtotal(items)
    discount = calculate_discount(subtotal, coupon)

    total_after_discount = subtotal - discount
    if total_after_discount < 0:
        total_after_discount = 0

    tax = calculate_tax(total_after_discount)
    total = total_after_discount + tax

    order_id = generate_order_id(user_id, items)

    return build_response(
        order_id=order_id,
        user_id=user_id,
        currency=currency,
        subtotal=subtotal,
        discount=discount,
        tax=tax,
        total=total,
        items_count=len(items),
    )
