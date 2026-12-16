import json
from pathlib import Path

DATA_FILE = Path("rental_properties.json")


def load_data():
    if not DATA_FILE.exists():
        return {"properties": [], "payments": []}

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
        if not isinstance(data, dict):
            raise ValueError

        properties = data.get("properties", [])
        payments = data.get("payments", [])

        if not isinstance(properties, list) or not isinstance(payments, list):
            raise ValueError

        return {"properties": properties, "payments": payments}

    except (OSError, json.JSONDecodeError, ValueError):
        print("Warning: Could not load data. Starting with an empty database.")
        return {"properties": [], "payments": []}


def save_data(data):
    DATA_FILE.write_text(
        json.dumps(data, indent=4, ensure_ascii=False),
        encoding="utf-8"
    )


def next_id(items):
    return max(
        (item.get("id", 0) for item in items
         if isinstance(item.get("id"), int)),
        default=0
    ) + 1


def add_property(data):
    address = input("Property address: ").strip()
    tenant = input("Tenant name: ").strip()

    if not address or not tenant:
        print("Address and tenant name are required.")
        return

    try:
        rent = float(input("Monthly rent amount: "))
        if rent <= 0:
            raise ValueError
    except ValueError:
        print("Rent must be a positive number.")
        return

    property_id = next_id(data["properties"])

    data["properties"].append({
        "id": property_id,
        "address": address,
        "tenant": tenant,
        "monthly_rent": round(rent, 2)
    })

    save_data(data)
    print(f"Property registered with ID {property_id}.")


def list_properties(data):
    if not data["properties"]:
        print("No properties registered.")
        return

    for item in data["properties"]:
        print(
            f"[{item['id']}] {item['address']} | "
            f"Tenant: {item['tenant']} | "
            f"Monthly rent: {item['monthly_rent']:.2f}"
        )


def record_payment(data):
    if not data["properties"]:
        print("Register a property first.")
        return

    list_properties(data)

    try:
        property_id = int(input("Property ID: "))
    except ValueError:
        print("Enter a valid ID.")
        return

    property_item = next(
        (item for item in data["properties"]
         if item.get("id") == property_id),
        None
    )

    if property_item is None:
        print("Property not found.")
        return

    month = input("Payment month (YYYY-MM): ").strip()

    try:
        from datetime import datetime
        datetime.strptime(month, "%Y-%m")
    except ValueError:
        print("Use the YYYY-MM date format.")
        return

    if any(
        item.get("property_id") == property_id
        and item.get("month") == month
        for item in data["payments"]
    ):
        print("A payment record already exists for this property and month.")
        return

    try:
        amount = float(input("Amount paid: "))
        if amount < 0 or amount > property_item["monthly_rent"]:
            raise ValueError
    except ValueError:
        print("Enter an amount between zero and the monthly rent.")
        return

    data["payments"].append({
        "id": next_id(data["payments"]),
        "property_id": property_id,
        "month": month,
        "amount_paid": round(amount, 2)
    })

    save_data(data)
    print("Payment record saved.")


def payment_overview(data):
    if not data["properties"]:
        print("No properties registered.")
        return

    for property_item in data["properties"]:
        print(f"\n{property_item['address']} - {property_item['tenant']}")

        payments = [
            item for item in data["payments"]
            if item.get("property_id") == property_item["id"]
        ]

        if not payments:
            print("No payment records.")
            continue

        for payment in sorted(payments, key=lambda x: x.get("month", "")):
            paid = payment.get("amount_paid", 0)
            balance = max(0, property_item["monthly_rent"] - paid)

            if paid >= property_item["monthly_rent"]:
                status = "Paid"
            elif paid > 0:
                status = "Partially Paid"
            else:
                status = "Unpaid"

            print(
                f"  {payment['month']} | Paid: {paid:.2f} | "
                f"Balance: {balance:.2f} | {status}"
            )


def search_property(data):
    keyword = input("Search by address or tenant: ").strip().lower()

    if not keyword:
        print("Enter a search term.")
        return

    results = [
        item for item in data["properties"]
        if keyword in item.get("address", "").lower()
        or keyword in item.get("tenant", "").lower()
    ]

    if not results:
        print("No matching properties found.")
        return

    for item in results:
        print(
            f"[{item['id']}] {item['address']} | "
            f"{item['tenant']} | {item['monthly_rent']:.2f}"
        )


def delete_property(data):
    list_properties(data)

    try:
        property_id = int(input("Property ID to delete: "))
    except ValueError:
        print("Enter a valid ID.")
        return

    property_item = next(
        (item for item in data["properties"]
         if item.get("id") == property_id),
        None
    )

    if property_item is None:
        print("Property not found.")
        return

    confirmation = input("Delete property and its payment records? (yes/no): ")
    if confirmation.strip().lower() != "yes":
        print("Deletion cancelled.")
        return

    data["properties"] = [
        item for item in data["properties"]
        if item.get("id") != property_id
    ]

    data["payments"] = [
        item for item in data["payments"]
        if item.get("property_id") != property_id
    ]

    save_data(data)
    print("Property and related payment records deleted.")


def main():
    data = load_data()

    while True:
        print("\n=== Rental Property Manager ===")
        print("1. Add property")
        print("2. List properties")
        print("3. Record rent payment")
        print("4. Payment overview")
        print("5. Search properties")
        print("6. Delete property")
        print("7. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_property(data)
        elif choice == "2":
            list_properties(data)
        elif choice == "3":
            record_payment(data)
        elif choice == "4":
            payment_overview(data)
        elif choice == "5":
            search_property(data)
        elif choice == "6":
            delete_property(data)
        elif choice == "7":
            print("Goodbye!")
            break
        else:
            print("Invalid option.")


if __name__ == "__main__":
    main()
