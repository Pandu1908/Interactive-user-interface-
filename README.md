# UI Elements
token_input = widgets.Password(description="Auth Token:", placeholder="Paste Bearer Token")
pickup_input = widgets.Text(description="Pickup Lat,Lng:", placeholder="12.9716,77.5946")
drop_input = widgets.Text(description="Drop Lat,Lng:", placeholder="12.9352,77.6245")
btn_fare = widgets.Button(description="Check Price", button_style="info")
btn_book = widgets.Button(description="Book Ride", button_style="danger", disabled=True)
output = widgets.Output()

global_services = {}

def get_coords(text_input):
    lat, lng = map(float, text_input.value.split(','))
    return lat, lng

def on_fare_clicked(b):
    global global_services
    with output:
        output.clear_output()
        if not token_input.value:
            print("Error: Missing Authorization Token.")
            return
        
        client = RapidoClient(token_input.value)
        pickup = get_coords(pickup_input)
        drop = get_coords(drop_input)
        
        print("Fetching fare details...")
        data = client.fetch_fare(pickup, drop)
        
        if "error" in data or "services" not in data:
            print("Failed to get fare:", data)
            return
            
        global_services = data["services"]
        for service in global_services:
            print(f"Service: {service['name']} | Price: ₹{service['fare']} | ID: {service['id']}")
        btn_book.disabled = False

def on_book_clicked(b):
    with output:
        if not global_services:
            print("Please fetch fare details first.")
            return
        
        client = RapidoClient(token_input.value)
        pickup = get_coords(pickup_input)
        drop = get_coords(drop_input)
        
        # Defaulting to the first available service (usually Bike)
        target_service = global_services[0]['id']
        print(f"Requesting captain for service ID: {target_service}...")
        
        res = client.create_booking(pickup, drop, target_service)
        print("API Response:", json.dumps(res, indent=2))

btn_fare.on_click(on_fare_clicked)
btn_book.on_click(on_book_clicked)

# Layout Display
display(token_input, pickup_input, drop_input, widgets.HBox([btn_fare, btn_book]), output)
