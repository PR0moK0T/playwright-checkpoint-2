# Page snapshot

```yaml
- generic [ref=e2]:
  - banner [ref=e3]:
    - generic [ref=e4]:
      - heading "Hexlet Store" [level=1] [ref=e5]
      - navigation [ref=e6]:
        - list [ref=e7]:
          - listitem [ref=e8]:
            - link "Store" [ref=e9] [cursor=pointer]:
              - /url: /
          - listitem [ref=e10]:
            - link "Cart" [ref=e11] [cursor=pointer]:
              - /url: /cart
            - generic [ref=e12]: "1"
          - button "Language" [ref=e14] [cursor=pointer]
  - status:
    - generic: Loading...
  - contentinfo [ref=e15]:
    - generic [ref=e16]:
      - text: created by
      - link "Hexlet" [ref=e17] [cursor=pointer]:
        - /url: https://ru.hexlet.io
      - paragraph [ref=e18]: version 1
```