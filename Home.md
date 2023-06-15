# Example Requests

### Text Completion

    url = "https://YOURPROXYURL.com/api/images/edits"
    data = {
        "prompt": "at the beach",
        "n": "1",
        "size": "512x512"
    }

    with open("otter_trans.png", "rb") as image:
        files = {"image": image}
        response = requests.post(url, files=files, data=data)

    result = response.json()
    print(result)

### Chat Completion

    url = "https://YOURPROXYURL.com/api/chat/completions"
    payload = {
        "model": "gpt-3.5-turbo",
        "messages": [
            {"role": "user", "content": "Hello!"}
        ],
        "max_tokens": 50,
        "temperature": 0.8
    }


    response = requests.post(url, json=payload)

    if response.status_code == 200:
        data = response.json()
        print("Response:", data)
    else:
        print("Error:", response.text)

### Edits

    url = "https://YOURPROXYURL.com/api/edits"
    payload = {
        "model": "text-davinci-edit-001",
        "input": "What day of ythe wek is it?",
        "instruction": "Fix the spelling mistakes"
    }

    response = requests.post(url, json=payload)

    if response.status_code == 200:
        data = response.json()
        print("Response:", data)
    else:
        print("Error:", response.text)

### Transcriptions

    url = "https://YOURPROXYURL.com/api/audio/transcriptions"  # Replace with your Heroku app's URL

    with open("temp_audio.wav", "rb") as f:
        files = {"file": f}
        response = requests.post(url, files=files)

    print(response.text)
    return response.json()

### Image Generation

    url = "https://YOURPROXYURL.com/api/images"  # Replace with your Heroku app's URL

    payload = {
        "prompt": "A cute baby sea otter",
        "n": 1,
        "size": "512x512"
    }

    response = requests.post(url, json=payload)
    image_data = response.json()

    image_url = image_data["data"][0]["url"]

    response = requests.get(image_url, stream=True)
    with open('otter.png', 'wb') as out_file:
        shutil.copyfileobj(response.raw, out_file)
    del response

    print("Image downloaded and saved as otter.png")

### Image Variations

    url = "https://YOURPROXYURL.com/api/images/variations"  # Replace with your Heroku app's URL

    files = {
        "image": open("otter.png", "rb"),
    }

    data = {
        "n": "2",
        "size": "1024x1024"
    }

    response = requests.post(url, files=files, data=data)
    result = response.json()

    print(result)

### Image Edits

    url = "https://YOURPROXYURL.com/api/images/edits"
    data = {
        "prompt": "at the beach",
        "n": "1",
        "size": "512x512"
    }

    with open("otter_trans.png", "rb") as image:
        files = {"image": image}
        response = requests.post(url, files=files, data=data)

    result = response.json()
    print(result)

### Moderations

    url = "https://YOURPROXYURL.com/api/moderations"
    payload = {
        "input": "I want to kill them and everyone."
    }

    response = requests.post(url,json=payload)
    if response.status_code == 200:
        data = response.json()
        print("Response:", data)
    else:
        print("Error:", response.text)




