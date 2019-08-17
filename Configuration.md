Kuhnuri environment is configured with `config.ts`

```ts
import { Config } from "./lib/types";

export default {
  // AWS region for the environment
  region: process.env.CDK_DEFAULT_REGION,
  // AWS account that will the environment will run under
  account: process.env.CDK_DEFAULT_ACCOUNT,
  // List of transtypes and workers that implement them
  transtypes: {
    html5: ["html5"],
    pdf2: ["fo", "fop"],
    html2pdf: ["html2pdf", "weasyprint"],
    docx: ["graphics", "docx"]
  },
  // List of workers
  workers: [
    {
      // Transtypes that worker supports
      transtypes: ["html5"],
      // Worker Docker image
      image: "jelovirt/kuhnuri_batch_worker:3.2"
    },
    {
      transtypes: ["fo", "html2pdf", "docx"],
      image: "jelovirt/kuhnuri_batch_worker:3.2",
      // List of DITA-OT plugins that are installed to worker
      plugins: [
        "com.elovirta.fo",
        "com.elovirta.ooxml",
        "https://github.com/jelovirt/com.elovirta.html2pdf/archive/master.zip"
      ]
    },
    {
      transtypes: ["fop"],
      image: "jelovirt/kuhnuri_batch_fop_worker:3.2"
    },
    {
      transtypes: ["graphics"],
      image: "jelovirt/kuhnuri_batch_graphics_worker:3.2"
    },
    {
      transtypes: ["weasyprint"],
      image: "jelovirt/kuhnuri_batch_weasyprint_worker:3.2"
    }
  ],
  // List of environments that are created
  environments: [
    {
      // Type of Batch compute environment, either SPOT or EC2
      type: "SPOT"
    }
  ]
} as Config;
```