## 👋 Cách tính Token.

Các mô hình của chúng tôi hiểu và xử lý văn bản bằng cách phân tách nó thành các mã thông báo (tokens). Các mã thông báo có thể là các từ hoặc chỉ là các đoạn ký tự. Ví dụ, từ "hamburger" được phân tách thành các mã thông báo "ham", "bur" và "ger", trong khi một từ ngắn và phổ biến như "pear" chỉ là một mã thông báo. Nhiều mã thông báo bắt đầu bằng khoảng trắng, ví dụ như " hello" và " bye".

Số mã thông báo được xử lý trong một yêu cầu API cụ thể phụ thuộc vào độ dài của cả đầu vào và đầu ra của bạn. Như một quy tắc đại khái, 1 mã thông báo tương đương khoảng 4 ký tự hoặc 0,75 từ đối với văn bản tiếng Anh. Một giới hạn cần lưu ý là câu hỏi của bạn và phần hoàn thành được tạo ra phải có tổng chiều dài tối đa của bối cảnh mô hình (đối với hầu hết các mô hình, giới hạn này là 2048 mã thông báo, tương đương khoảng 1500 từ). Hãy kiểm tra công cụ [tokenizer](https://platform.openai.com/tokenizer) của chúng tôi để biết thêm về cách văn bản chuyển đổi thành mã thông báo.

Thông tin chi tiết từ nhà cung cấp: [OpenAI](https://platform.openai.com/docs/introduction/tokens)

## 👋 How to calculate Token?

Our models understand and process text by breaking it down into tokens. Tokens can be words or just chunks of characters. For example, the word “hamburger” gets broken up into the tokens “ham”, “bur” and “ger”, while a short and common word like “pear” is a single token. Many tokens start with a whitespace, for example “ hello” and “ bye”.

The number of tokens processed in a given API request depends on the length of both your inputs and outputs. As a rough rule of thumb, 1 token is approximately 4 characters or 0.75 words for English text. One limitation to keep in mind is that your text prompt and generated completion combined must be no more than the model's maximum context length (for most models this is 2048 tokens, or about 1500 words). Check out our [tokenizer tool](https://platform.openai.com/tokenizer) to learn more about how text translates to tokens.

More detail information here: [OpenAI](https://platform.openai.com/docs/introduction/tokens)