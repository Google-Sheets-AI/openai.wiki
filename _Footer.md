function callOpenAI(prompt) {
  var apiKey = "your-api-key";
  var url = "https://api.openai.com/v1/completions";

  var options = {
    method: "post",
    contentType: "application/json",
    headers: {"Authorization": "Bearer " + apiKey},
    payload: JSON.stringify({
      model: "gpt-4",
      prompt: prompt,
      max_tokens: 100
    })
  };

  var response = UrlFetchApp.fetch(url, options);
  var json = response.getContentText();
  var result = JSON.parse(json);
  return result.choices[0].text.trim();
}