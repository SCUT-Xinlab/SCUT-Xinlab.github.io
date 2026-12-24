---
# Leave the homepage title empty to use the site title
title:
date: 2022-10-24
type: landing
design:
  css_class: lab-redesign-page

sections:
  - block: hero
    design:
      css_class: "custom-hero"
      columns: "1"
    content:
      # title: "Zhang Xin"
      image:
        filename: "person.png"
      text: |
        <div class="text-content">
        <h2>Professor Xin Zhang</h2>
        <p>Xin Zhang is a professor and PhD supervisor. She serves as Head of the Department of Artificial Intelligence at the School of Electronics and Information, South China University of Technology, and Deputy Director of the Guangdong Provincial Engineering Research Center for Intelligent Computing for Population Brain Health. She received her bachelor’s degree from Northwestern Polytechnical University and her master’s and doctoral degrees in electrical and computer engineering from Oklahoma State University. From 2018 to 2020, she was a visiting scholar at the School of Medicine, University of North Carolina at Chapel Hill.</p>
        <p>As a member of Professor Xiangmin Xu’s research team, she works on artificial intelligence, computer vision, medical data analysis, and multimodal large models, and contributes to AI education and student training. She has led research projects funded by the National Natural Science Foundation of China, Guangdong provincial science and technology programs and natural science funds, Guangzhou research and innovation funds, Tencent, and Microsoft Research, and participated in national key R&D projects. She has published nearly 100 research papers in leading venues including ICML, ICCV, AAAI, MICCAI, IEEE T-MI, Medical Image Analysis, IEEE T-NNLS, and IEEE T-MM. Her honors include one first prize for Guangdong Science and Technology Progress, one grand prize and one first prize for Guangdong Teaching Achievement. She serves on the MICS committee, the CCF technical committees on computer vision and digital medicine, and the CAAI technical committee on pattern recognition, and is a board member and deputy secretary-general of the Guangdong Society of Image and Graphics.</p>
        <p>The laboratory emphasizes research training and innovation for undergraduate and graduate students. Student research has been accepted by leading international conferences and journals, including ICML, AAAI, and MICCAI. Students have received national scholarships for master’s students and national first and second prizes at the EDA Elite Challenge of the China Graduate IC Innovation Competition. Alumni have pursued doctoral study at North Carolina State University or joined organizations including ByteDance, Alibaba Group, China Southern Power Grid, XPENG, and the Guangzhou Municipal Public Security Bureau.</p>
        <p>The laboratory welcomes applications from undergraduates, prospective PhD students, and postdoctoral researchers on an ongoing basis, particularly those interested in artificial intelligence and interdisciplinary research.</p>
        <p><a href="/en/author/xin-zhang/">Personal academic profile →</a></p>
        </div>



  
  - block: collection
    content:
      title: '📣 News Highlights'
      subtitle:
      text:
      count: 5
      filters:
        author: ''
        category: ''
        exclude_featured: false
        publication_type: ''
        tag: ''
      offset: 0
      order: desc
      page_type: post
    design:
      view: news
      columns: '1'
  
  # - block: markdown
  #   content:
  #     title:
  #     subtitle: ''
  #     text:
  #   design:
  #     columns: '1'
  #     background:
  #       image: 
  #         filename: coders.jpg
  #         filters:
  #           brightness: 1
  #         parallax: false
  #         position: center
  #         size: cover
  #         text_color_light: true
  #     spacing:
  #       padding: ['20px', '0', '20px', '0']
  #     css_class: fullscreen

  - block: collection
    content:
      title: '📑 Selected Publications'
      text: ""
      count: 11
      filters:
        folders:
          - publication
        tag: 'selected-publications'
      archive:
        enable: true
        link: 'publication/'
        text: 'View all publications and patents'
    design:
      view: citation
      columns: '1'


  - block: markdown
    content:
      title: '🚀 Join Our Lab'
      subtitle: ''
      text: |-
        Our lab's research areas include but are not limited to: computer vision, machine learning, medical data analysis (imaging, pathology, genomics, clinical records, etc.), and multi-modal large models.

        We welcome new members to join us. Requirements:

        - Passion for research, clear goals, self-discipline, and motivation
        - Strong interest in artificial intelligence research
        - Relevant project experience and programming skills

        If interested, please send your CV to [eexinzhang at scut.edu.cn](mailto:eexinzhang@scut.edu.cn?subject=Application%20to%20Join%20the%20Lab) with the subject **Application to Join the Lab**. 😃
    design:
      columns: '1'
      # background:
      #   color: white

  - block: markdown
    content:
      title:
      subtitle:
      text: |
        {{% cta cta_link="./people/" cta_text="Lab Members →" %}}
    design:
      columns: '1'
---
