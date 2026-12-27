# toposoid-deduction-unit-sentence-vector-match-web
This is a WEB API that works as a microservice within the Toposoid project.
Toposoid is a knowledge base construction platform.(see [Toposoid　Root Project](https://github.com/toposoid/toposoid.git))
This microservice provides the ability to identify the input text as a distributed representation using the [Bert model](https://github.com/google-research/bert) and match it against the knowledge graph. 

[![.github/workflows/action-main.yml](https://github.com/toposoid/toposoid-deduction-unit-sentence-vector-match-web/actions/workflows/action-main.yml/badge.svg)](https://github.com/toposoid/toposoid-deduction-unit-sentence-vector-match-web/actions/workflows/action-main.yml)

## Requirements
* Docker version 29.4.x, or later
* docker-compose version 5.1.x

## Recommended Environment For Standalone
* Required: at least 16GB of RAM
* Required: at least 32G of HDD(Total required Docker Image size)
* Please understand that since we are dealing with large models such as LLM, the Dockerfile size is large and the required machine SPEC is high.

## Setup For Standalone
```bssh
docker compose up
```
The first startup takes a long time until docker pull finishes.

## Usage
- Execute the following on the Docker host.

```bash
# Please refer to the following for information on registering data to try searching.
# ref. https://github.com/toposoid/toposoid-knowledge-register-web
#for example
TOKEN=$(docker exec -it $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-deduction-unit-sentence-vector-match-web/ {print $1}') bash -c "cd /app/toposoid-deduction-unit-sentence-vector-match-web && ./get_test_token.sh") && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -d '{
    "premiseList": [],
    "premiseLogicRelation": [],
    "claimList": [
        {
            "sentence": "自然界の法則がすべての慣性系で同じように成り立っている。",
            "lang": "ja_JP",
            "extentInfoJson": "{}",
            "isNegativeSentence": false,
            "knowledgeForImages":[],
            "knowledgeForTables": [],
            "knowledgeForDocument": {
              "id": "",
              "filename": "",
              "url": "",
              "titleOfTopPage": ""
            },
            "documentPageReference": {
              "pageNo": -1,
              "references": [],
              "tableOfContents": [],
              "headlines": []                
            }     
        }
    ],
    "claimLogicRelation": [
    ]
}
' http://localhost:9002/registerForManual


# Deduction
TOKEN=$(docker exec -it $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-deduction-unit-sentence-vector-match-web/ {print $1}') bash -c "cd /app/toposoid-deduction-unit-sentence-vector-match-web && ./get_test_token.sh") && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -d '{
  "analyzedSentenceObjects": [
    {
      "nodeMap": {
        "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-2": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "例外": "抽象物"
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "例外",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "れいがい",
            "normalizedNameYomi": "れいがい",
            "parentId": 3,
            "isDenialWord": false,
            "normalizedName": "例外",
            "currentId": 2,
            "morphemes": [
              "名詞,普通名詞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "未格"
          },
          "propositionId": "7c7bcc76-e0fb-48d7-b6a9-9a0c622daa90",
          "nodeId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-2",
          "sentenceId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d"
        },
        "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-3": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "": ""
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "なく",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "なく",
            "normalizedNameYomi": "ない",
            "parentId": 6,
            "isDenialWord": true,
            "normalizedName": "無い",
            "currentId": 3,
            "morphemes": [
              "形容詞,*,イ形容詞アウオ段,基本連用形"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "連用"
          },
          "propositionId": "7c7bcc76-e0fb-48d7-b6a9-9a0c622daa90",
          "nodeId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-3",
          "sentenceId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d"
        },
        "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-4": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "": ""
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "どの",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "どの",
            "normalizedNameYomi": "どの",
            "parentId": 5,
            "isDenialWord": false,
            "normalizedName": "どの",
            "currentId": 4,
            "morphemes": [
              "指示詞,連体詞形態指示詞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "連体"
          },
          "propositionId": "7c7bcc76-e0fb-48d7-b6a9-9a0c622daa90",
          "nodeId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-4",
          "sentenceId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d"
        },
        "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-5": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "": "",
              "系": "抽象物"
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "慣性系でも",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "かんせいけいでも",
            "normalizedNameYomi": "かんせいけい",
            "parentId": 6,
            "isDenialWord": false,
            "normalizedName": "慣性",
            "currentId": 5,
            "morphemes": [
              "名詞,普通名詞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "AND",
            "isConditionalConnection": false,
            "caseType": "デ格"
          },
          "propositionId": "7c7bcc76-e0fb-48d7-b6a9-9a0c622daa90",
          "nodeId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-5",
          "sentenceId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d"
        },
        "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-0": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "自然": "抽象物",
              "界": "抽象物"
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "自然界の",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "しぜんかいの",
            "normalizedNameYomi": "しぜんかい",
            "parentId": 1,
            "isDenialWord": false,
            "normalizedName": "自然",
            "currentId": 0,
            "morphemes": [
              "名詞,普通名詞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "ノ格"
          },
          "propositionId": "7c7bcc76-e0fb-48d7-b6a9-9a0c622daa90",
          "nodeId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-0",
          "sentenceId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d"
        },
        "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-1": {
          "localContext": {
            "domains": {
              "物理": "教育・学習;科学・技術",
              "": ""
            },
            "categories": {
              "物理": "抽象物",
              "法則": "抽象物"
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "物理法則は",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "ぶつりほうそくは",
            "normalizedNameYomi": "ぶつりほうそく",
            "parentId": 6,
            "isDenialWord": false,
            "normalizedName": "物理",
            "currentId": 1,
            "morphemes": [
              "名詞,普通名詞,*,*"
            ],
            "isMainSection": false,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "未格"
          },
          "propositionId": "7c7bcc76-e0fb-48d7-b6a9-9a0c622daa90",
          "nodeId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-1",
          "sentenceId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d"
        },
        "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-6": {
          "localContext": {
            "domains": {
              "": ""
            },
            "categories": {
              "成立": "抽象物"
            },
            "rangeExpressions": {
              "": {}
            },
            "namedEntities": {},
            "lang": "ja_JP",
            "properNouns": {},
            "knowledgeFeatureReferences": []
          },
          "predicateArgumentStructure": {
            "caseGroupType": 0,
            "surface": "成立する。",
            "casePhrase": "",
            "casePhraseId": "",
            "modalityType": "-",
            "dependType": "D",
            "surfaceYomi": "せいりつする。",
            "normalizedNameYomi": "せいりつ",
            "parentId": -1,
            "isDenialWord": false,
            "normalizedName": "成立",
            "currentId": 6,
            "morphemes": [
              "名詞,サ変名詞,*,*",
              "動詞,*,サ変動詞,基本形",
              "特殊,句点,*,*"
            ],
            "isMainSection": true,
            "nodeType": 1,
            "parallelType": "-",
            "isConditionalConnection": false,
            "caseType": "文末"
          },
          "propositionId": "7c7bcc76-e0fb-48d7-b6a9-9a0c622daa90",
          "nodeId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-6",
          "sentenceId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d"
        }
      },
      "edgeList": [
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "AND",
          "destinationId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-6",
          "sourceId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-5",
          "logicType": "-",
          "caseStr": "デ格"
        },
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-5",
          "sourceId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-4",
          "logicType": "-",
          "caseStr": "連体"
        },
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-6",
          "sourceId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-3",
          "logicType": "-",
          "caseStr": "連用"
        },
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-3",
          "sourceId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-2",
          "logicType": "-",
          "caseStr": "未格"
        },
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-6",
          "sourceId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-1",
          "logicType": "-",
          "caseStr": "未格"
        },
        {
          "hasInclusion": false,
          "dependType": "D",
          "parallelType": "-",
          "destinationId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-1",
          "sourceId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-0",
          "logicType": "-",
          "caseStr": "ノ格"
        }
      ],
      "knowledgeBaseSemiGlobalNode": {
        "propositionId": "7c7bcc76-e0fb-48d7-b6a9-9a0c622daa90",
        "localContextForFeature": {
          "lang": "ja_JP",
          "knowledgeFeatureReferences": []
        },
        "sentenceType": 1,
        "documentId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d",
        "sentenceId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d",
        "sentence": "自然界の物理法則は例外なくどの慣性系でも成立する。"
      },
      "deductionResult": {
        "authenticityType": 0,
        "coveredPropositionEdges": [],
        "evidenceKnowledgeList": [],
        "deductionPhaseType": 1
      }
    }
  ],
  "deductionConfiguration": {
    "actionModeType": 2,
    "llmModel": "",
    "llmModelHyperParameters": {},
    "maxTargetKnowledgeCount": 10
  }
}' http://localhost:9103/execute
```
## Output
```json
[
  {
    "propositionId": "7c7bcc76-e0fb-48d7-b6a9-9a0c622daa90",
    "sentenceId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d",
    "coveredPropositionEdges": [
      {
        "sourceNode": {
          "terminalSurface": "慣性系でも",
          "terminalId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-5",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2b5b4-7e14-7f4d-86f6-3d2fd4e6c2f0",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
                "featureType": 0,
                "similarity": 0.9230377
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingSentenceMatch",
              "nodeId": "",
              "sentenceId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            }
          ]
        },
        "destinationNode": {
          "terminalSurface": "成立する。",
          "terminalId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-6",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2b5b4-7e14-7f4d-86f6-3d2fd4e6c2f0",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
                "featureType": 0,
                "similarity": 0.9230377
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingSentenceMatch",
              "nodeId": "",
              "sentenceId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            }
          ]
        }
      },
      {
        "sourceNode": {
          "terminalSurface": "どの",
          "terminalId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-4",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2b5b4-7e14-7f4d-86f6-3d2fd4e6c2f0",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
                "featureType": 0,
                "similarity": 0.9230377
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingSentenceMatch",
              "nodeId": "",
              "sentenceId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            }
          ]
        },
        "destinationNode": {
          "terminalSurface": "慣性系でも",
          "terminalId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-5",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2b5b4-7e14-7f4d-86f6-3d2fd4e6c2f0",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
                "featureType": 0,
                "similarity": 0.9230377
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingSentenceMatch",
              "nodeId": "",
              "sentenceId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            }
          ]
        }
      },
      {
        "sourceNode": {
          "terminalSurface": "なく",
          "terminalId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-3",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2b5b4-7e14-7f4d-86f6-3d2fd4e6c2f0",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
                "featureType": 0,
                "similarity": 0.9230377
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingSentenceMatch",
              "nodeId": "",
              "sentenceId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            }
          ]
        },
        "destinationNode": {
          "terminalSurface": "成立する。",
          "terminalId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-6",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2b5b4-7e14-7f4d-86f6-3d2fd4e6c2f0",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
                "featureType": 0,
                "similarity": 0.9230377
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingSentenceMatch",
              "nodeId": "",
              "sentenceId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            }
          ]
        }
      },
      {
        "sourceNode": {
          "terminalSurface": "例外",
          "terminalId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-2",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2b5b4-7e14-7f4d-86f6-3d2fd4e6c2f0",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
                "featureType": 0,
                "similarity": 0.9230377
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingSentenceMatch",
              "nodeId": "",
              "sentenceId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            }
          ]
        },
        "destinationNode": {
          "terminalSurface": "なく",
          "terminalId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-3",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2b5b4-7e14-7f4d-86f6-3d2fd4e6c2f0",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
                "featureType": 0,
                "similarity": 0.9230377
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingSentenceMatch",
              "nodeId": "",
              "sentenceId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            }
          ]
        }
      },
      {
        "sourceNode": {
          "terminalSurface": "物理法則は",
          "terminalId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-1",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2b5b4-7e14-7f4d-86f6-3d2fd4e6c2f0",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
                "featureType": 0,
                "similarity": 0.9230377
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingSentenceMatch",
              "nodeId": "",
              "sentenceId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            }
          ]
        },
        "destinationNode": {
          "terminalSurface": "成立する。",
          "terminalId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-6",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2b5b4-7e14-7f4d-86f6-3d2fd4e6c2f0",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
                "featureType": 0,
                "similarity": 0.9230377
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingSentenceMatch",
              "nodeId": "",
              "sentenceId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            }
          ]
        }
      },
      {
        "sourceNode": {
          "terminalSurface": "自然界の",
          "terminalId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-0",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2b5b4-7e14-7f4d-86f6-3d2fd4e6c2f0",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
                "featureType": 0,
                "similarity": 0.9230377
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingSentenceMatch",
              "nodeId": "",
              "sentenceId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            }
          ]
        },
        "destinationNode": {
          "terminalSurface": "物理法則は",
          "terminalId": "7e3284f4-f14f-402d-b5f0-cbaa49ed400d-1",
          "isConfirmed": true,
          "terminalUrl": "",
          "matchedKnowledgeNodes": [
            {
              "propositionId": "01a2b5b4-7e14-7f4d-86f6-3d2fd4e6c2f0",
              "isNegativeMeaning": false,
              "featureInfo": {
                "featureId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
                "featureType": 0,
                "similarity": 0.9230377
              },
              "nodeType": 1,
              "deductionUnit": "EmbeddingSentenceMatch",
              "nodeId": "",
              "sentenceId": "01a2b5b4-7e15-7dbb-89a7-053d6c21c52d",
              "isDenialWord": false,
              "caseNameOnEdge": ""
            }
          ]
        }
      }
    ]
  }
]
```

## For details on Input Json
see below.
* ref. https://github.com/toposoid/toposoid-deduction-admin-web?tab=readme-ov-file#json-details

# Note
* This microservice uses 9103 as the default port.
* If you want to run in a remote environment or a virtual environment, change PRIVATE_IP_ADDRESS in docker-compose.yml according to your environment.
* The memory allocated to Neo4J can be adjusted with NEO4J_dbms_memory_heap_max__size in docker-compose.yml.

## License
This program is offered under a commercial and under the AGPL license.
For commercial licensing, contact us at https://toposoid.com/contact.  For AGPL licensing, see below.

AGPL licensing:
This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.


## Author
* Makoto Kubodera([Linked Ideal LLC.](https://linked-ideal.com/))

Thank you!
