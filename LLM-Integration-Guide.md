**The application currently supports the following LLM providers:**

* Gemini
* Ollama
* OpenAI

## Interacting with LLMs

```ruby
Integrations::Llm::Api.llm_instance(provider: :gemini).chat("Who is the president of usa?")

# Response
# <data ResponseObject
#   status=:ok,
#   data="As of October 2023, the President of the United States is Joe Biden.">
```

To use a specific model:

```ruby
Integrations::Llm::Api.llm_instance(
  provider: :gemini,
  model: "gemini-2.5-pro"
).chat("Who is the president of the USA?")
```


## Adding Support for a new LLM

We use [RubyLLM](https://rubyllm.com) as the underlying client to interact with all supported LLM providers. 

**Step 1: Configure API Key**

Add the new provider’s API key in the initializer file.

```ruby
# config/initializers/ruby_llm.rb

RubyLLM.configure do |config|
  config.new_provider_api_key = Rails.application.credentials.dig(:llm_token, :new_provider)
end
```

For more details, refer [here](https://rubyllm.com/configuration/#api-keys).

**Step 2: Implement the Provider**

* Create a new class under `lib/integrations/llm` directory.
* The class must inherit from `Integrations::Llm::Api`.
* Implement all required interface methods defined in the `Api` class.
* Whenever a new interface needs to be created, define it in the Api class too.

> If new functionality is required, define the new interface method in `Integrations::Llm::Api` and then implement it in all providers.

**Step 3: Register the Provider**

Add your new provider to `Integrations::Llm::Api`:

```ruby
def self.supported_llms
  {
    // ...
    new_provider: Integrations::Llm::NewProvider
  }
end
```