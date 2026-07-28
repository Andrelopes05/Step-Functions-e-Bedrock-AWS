# Step-Functions-e-Bedrock-AWS
Um AWS Step Functions state machine que orquestra chamadas ao Amazon Bedrock, usando o modelo Claude 3 Haiku, para gerar sugestões de um jantar romântico em 3 etapas encadeadas

{
  "Comment": "An example of using Bedrock to chain prompts and their responses together.",
  "StartAt": "Initialize",
  "QueryLanguage": "JSONata",
  "States": {
    "Initialize": {
      "Type": "Pass",
      "Next": "Invoke model with prompt",
      "Assign": {
        "counter": "{% $count($states.input.prompts) %}",
        "conversation_history": [
          ""
        ],
        "input_prompts": "{% $reverse($states.input.prompts) %}"
      }
    },
    "Invoke model with prompt": {
      "Type": "Task",
      "Resource": "arn:aws:states:::bedrock:invokeModel",
      "Arguments": {
        "ModelId": "arn:aws:bedrock:sa-east-1::foundation-model/anthropic.claude-3-haiku-20240307-v1:0",
        "Body": {
          "anthropic_version": "bedrock-2023-05-31",
          "max_tokens": 2000,
          "messages": [
            {
              "role": "user",
              "content": [
                {
                  "type": "text",
                  "text": "Estou programando um jantar romantico, neste jantar irei pedir um macarrão, me de uma lista de 3 itens q combinam em uma experiencia gastronomica"
                }
              ]
            }
          ]
        },
        "ContentType": "application/json",
        "Accept": "application/json"
      },
      "Assign": {
        "conversation_history": "{% $append($conversation_history, $states.result.Body.content[0].text) %}",
        "counter": "{% $counter - 1 %}"
      },
      "Next": "Invoke model with prompt (2)",
      "Output": {
        "result_one": "{% $states.result.Body.content[0].text %}"
      }
    },
    "Invoke model with prompt (2)": {
      "Type": "Task",
      "Resource": "arn:aws:states:::bedrock:invokeModel",
      "Arguments": {
        "ModelId": "arn:aws:bedrock:sa-east-1::foundation-model/anthropic.claude-3-haiku-20240307-v1:0",
        "Body": {
          "anthropic_version": "bedrock-2023-05-31",
          "max_tokens": 2000,
          "messages": [
            {
              "role": "user",
              "content": [
                {
                  "type": "text",
                  "text": "Liste duas bebidas que acompanhem um jantar romantico"
                }
              ]
            }
          ]
        },
        "ContentType": "application/json",
        "Accept": "application/json"
      },
      "Assign": {
        "conversation_history": "{% $append($conversation_history, $states.result.Body.content[0].text) %}",
        "counter": "{% $counter - 1 %}"
      },
      "Next": "Invoke model with prompt (1)",
      "Output": {
        "result_one": "{% $states.result.Body.content[0].text %}"
      }
    },
    "Invoke model with prompt (1)": {
      "Type": "Task",
      "Resource": "arn:aws:states:::bedrock:invokeModel",
      "Arguments": {
        "ModelId": "arn:aws:bedrock:sa-east-1::foundation-model/anthropic.claude-3-haiku-20240307-v1:0",
        "Body": {
          "anthropic_version": "bedrock-2023-05-31",
          "max_tokens": 2000,
          "messages": [
            {
              "role": "user",
              "content": [
                {
                  "type": "text",
                  "text": "Liste um lugar perfeito para jantar romantico em paris"
                }
              ]
            }
          ]
        },
        "ContentType": "application/json",
        "Accept": "application/json"
      },
      "Assign": {
        "conversation_history": "{% $append($conversation_history, $states.result.Body.content[0].text) %}",
        "counter": "{% $counter - 1 %}"
      },
      "End": true,
      "Output": {
        "result_one": "{% $states.result.Body.content[0].text %}"
      }
    }
  }
}
