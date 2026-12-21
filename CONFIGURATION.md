# დაყენება და ტესტი

## სამუშაო გარემო

საჭიროა ადგილობრივი n8n, მოქმედი WAHA WhatsApp სესიით, Gmail OAuth2 და 1C OData ინტეგრაციის ანგარიში. არსებული Windows/Docker გარემოს გამოყენებისას შეამოწმე, რომ `n8n-local` და `waha` ერთ `n8n-waha` ქსელში არიან.

```powershell
docker ps --format 'table {{.Names}}\t{{.Ports}}\t{{.Networks}}'
```

ჩვეულებრივ, n8n-ის რედაქტორი იხსნება `http://localhost:5678`-ზე, ხოლო WAHA-ს პანელი `http://localhost:3000/dashboard/`-ზე. სერვისები ერთმანეთს Docker-ის სახელებით უკავშირდებიან. თუ ინსტალაცია ჯერ არ გაქვს, გამოიყენე [n8n-ის Docker ინსტრუქცია](https://docs.n8n.io/hosting/installation/docker/) და [WAHA-ს ინსტალაციის ინსტრუქცია](https://waha.devlike.pro/docs/how-to/install/).

## n8n-ის პარამეტრები

workflow შემოიტანე **Import from File**-ით. იმპორტირებული ვერსია არააქტიურია და პარამეტრები შენს გარემოზე უნდა მოარგო.

| სად | რა უნდა მიუთითო |
| --- | --- |
| `Config → wahaUrl` | `http://waha:3000` საერთო Docker ქსელში, ან WAHA-ს მისაწვდომი მისამართი |
| `Config → session` | WAHA-ს სესიის სახელი, ნაგულისხმევად `default` |
| `Config → chatId` | საცდელი WhatsApp ჩატის ზუსტი WAHA ID |
| `Config → allowedVoters` | ნებადართული WAHA voter ID-ები, მძიმით გამოყოფილი. შედარება ხდება სრული ID-ით, მათ შორის `@c.us` ან `@lid` სუფიქსით. ცარიელი ველი ამ დამატებით შეზღუდვას არ იყენებს |
| `Config → odataBase` | შენი **სატესტო** OData ბაზის URL `/odata/standard.odata`-მდე, ბოლოში სლეშის გარეშე |
| `Config → docEntity` | ნაგულისხმევად `Document_TMS_ЗапросыИзминенияЗаказов` |
| `Gmail Trigger → Filters → Search` | ჩაანაცვლე `sender@example.com` კორექტირების გამომგზავნის რეალური მისამართით. შეინარჩუნე `subject:კორექტირება` |

### Credentials

შექმენი credentials პირდაპირ n8n-ში და აირჩიე შესაბამის კვანძებზე.

| დანიშნულება | credential | კვანძები |
| --- | --- | --- |
| Gmail | Gmail OAuth2, შემომავალი წერილების მიმღები ანგარიშით | `Gmail Trigger` |
| n8n → WAHA | Header Auth. სახელი `X-Api-Key`, მნიშვნელობა WAHA-ს API გასაღები | `Send Details`, `Send Poll`, `Send Confirmation` |
| WAHA → n8n | ცალკე Header Auth. სახელი `X-WAHA-Webhook-Token`, მნიშვნელობა ახალი საიდუმლო ტოკენი | `WAHA Webhook` |
| 1C | Basic Auth, სატესტო დოკუმენტების წაკითხვისა და შეცვლის უფლებით | `Find 1C Document`, `Save 1C Status`, `Verify 1C Status` |

ადგილობრივი Gmail OAuth-ისთვის Google Cloud-ში ჩართე Gmail API და შექმენი **Web application** OAuth client. Google-ის **Authorized redirect URIs**-ში გადაიტანე n8n-ის credential ფანჯარაში ნაჩვენები URL. ადგილობრივი ინსტალაციისთვის ტიპური მისამართია `http://localhost:5678/rest/oauth2-credential/callback`. Client ID და Client Secret შეიყვანე n8n-ში და გაიარე Google ავტორიზაცია. [Gmail OAuth-ის ინსტრუქცია](https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service/)

### WAHA webhook

WAHA-ს სესიის პარამეტრებში დაამატე webhook. აირჩიე მხოლოდ `poll.vote` და მიუთითე `http://n8n-local:5678/webhook/waha-poll` საერთო Docker ქსელში. **Custom Headers**-ში დაამატე `X-WAHA-Webhook-Token` და იგივე მნიშვნელობა, რომელიც n8n-ის შემომავალი webhook-ის credential-ში ჩაწერე. თუ სესია განახლებისას გადაიტვირთება, დაელოდე `WORKING` მდგომარეობას. [WAHA Webhooks](https://waha.devlike.pro/docs/how-to/events/)

## სრული ტესტი

1. სატესტო 1C-ში შექმენი გატარებული დოკუმენტი `КУтверждению` სტატუსით. დარწმუნდი, რომ OData ამ ნომერზე ერთ ზუსტ ჩანაწერს აბრუნებს.
2. თუ ძველი workflow უკვე იყენებს იგივე webhook გზას, ახალი ვერსიის გამოქვეყნებამდე მოაგვარე მისამართის კონფლიქტი. სატესტო workflow-ზე გამოიყენე **Publish**.
3. ფილტრში მითითებული გამგზავნიდან გააგზავნე ახალი კორექტირების წერილი OAuth-ით დაკავშირებულ Gmail ანგარიშზე. წერილში უნდა იყოს `ცვლილების მოთხოვნის ნომერი: <ნომერი>` და HTML ცხრილი `ნომენკლატურა` სვეტით. შეინარჩუნე დოკუმენტის ნომრის საწყისი ნულები.
4. n8n-ის **Executions**-ში შეამოწმე გაგზავნა და `Save Poll Mapping`. მიეცი ხმა სწორედ ახალ გამოკითხვაში. workflow სტატიკურ მონაცემებში ინახავს ახალ გამოკითხვას გამოქვეყნებული ტრიგერის გაშვებისას.
5. ხმის გაშვებაში შეამოწმე `Save 1C Status`, `Verify 1C Status` და `Send Confirmation`. 1C-ში `Posted` უნდა დარჩეს `true`. უარყოფის ტესტი ცალკე დასადასტურებელ დოკუმენტზე გაუშვი.

| სად ჩერდება | რა გადაამოწმო |
| --- | --- |
| `Send Details` და კავშირის შეცდომა | WAHA მუშაობს თუ არა და მისაწვდომია თუ არა n8n-იდან. Docker-ში გამოიყენე `waha` სერვისის მისამართი |
| `Send Details` და `401` | სწორია თუ არა `X-Api-Key` credential |
| ხმა n8n-ში არ ჩანს | WAHA-ში არჩეულია თუ არა `poll.vote`, სწორია თუ არა custom header და workflow გამოქვეყნებულია თუ არა. სამუშაო მისამართის გზაა `/webhook/waha-poll` |
| `Parse Vote` აბრუნებს `unknown poll` | მიეცი ხმა ახალი გამოქვეყნებული გაშვებით შექმნილ გამოკითხვას |
| 1C-ში ნომერი არ იძებნება | გადაამოწმე სატესტო ბაზის მისამართი და დოკუმენტის ზუსტი ნომერი |
| 1C-ში ჩაწერა ვერ დადასტურდა | შეამოწმე `Save 1C Status` და `Verify 1C Status` შედეგები და ანგარიშის ჩაწერის უფლება |

რეალურ 1C-ზე გადასვლისას შეცვალე ბაზის მისამართი და საჭირო credential მხოლოდ მას შემდეგ, რაც სატესტო ბაზაზე ორივე გადაწყვეტილება დადასტურდება.
