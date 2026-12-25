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
      # title: "张鑫"
      image:
        filename: "person.png"
      text: |
        <div class="text-content">
        <h2>张鑫 教授</h2>
        <p>张鑫，博士，教授，博士生导师。现任华南理工大学电子与信息学院人工智能系主任、广东省全民脑健康全域智算工程研究中心副主任。本科毕业于西北工业大学，获美国俄克拉荷马州立大学（Oklahoma State University）电子与计算机工程专业硕士和博士学位，2018—2020年赴美国北卡罗来纳大学教堂山分校（University of North Carolina at Chapel Hill）医学院访学。</p>
        <p>隶属徐向民教授团队，长期深耕人工智能、计算机视觉、医学数据分析和多模态大模型，开展人工智能相关教学与人才培养工作。主持国家自然科学基金、广东省科技计划、广东省自然科学基金、广州市创新科研基金及腾讯、微软研究院等多项科研项目，参与多项科技部重点研发计划项目。在 ICML、ICCV、AAAI、MICCAI、IEEE T-MI、Medical Image Analysis、IEEE T-NNLS、IEEE T-MM 等期刊和会议发表高水平论文近百篇。获广东省科技进步奖一等奖1项、广东省教学成果奖特等奖1项及一等奖1项。现任中国医学图像计算青年研讨会（MICS）委员，中国计算机学会计算机视觉专业委员会、数字医学委员会委员，中国人工智能学会模式识别专业委员会委员，以及广东省图像图形学会理事、副秘书长。</p>
        <p>实验室重视本科生和研究生的科研训练与创新能力培养。学生研究成果获 ICML、AAAI、MICCAI 等国际重要会议及高水平期刊录用；多位同学获硕士研究生国家奖学金，实验室学生获中国研究生创“芯”大赛 EDA 精英挑战赛全国一等奖、二等奖等荣誉。毕业生赴北卡罗来纳州立大学继续攻读博士学位，或就职于字节跳动、阿里巴巴集团、南方电网、小鹏汽车、广州市公安局等单位。</p>
        <p>本实验室长期招收本科生、博士生和博士后，欢迎对人工智能及相关交叉研究感兴趣的同学和青年学者加入。</p>
        <p><a href="/zh/author/xin-zhang/">导师个人主页 →</a></p>
        </div>


  
  - block: collection
    content:
      title: '📣 主要新闻'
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
      title: '📑 代表论文'
      text: ""
      count: 12
      filters:
        folders:
          - publication
        tag: 'selected-publications'
      archive:
        enable: true
        link: 'publication/'
        text: '查看全部论文与专利'
    design:
      view: citation
      columns: '1'


  - block: markdown
    content:
      title: '🚀 实验室招新'
      subtitle: ''
      text: |-
        实验室的研究方向包括但不限于：计算机视觉、机器学习、医学数据分析（影像、病理、基因、病例等各种数据）、多模态大模型等。

        我们欢迎新同学的加入，要求如下：

        - 热爱钻研、目标明确、自律自驱
        - 对人工智能领域的研究充满兴趣
        - 具有一定的项目经验以及编程能力

        感兴趣的同学请将个人简历发送至邮箱：[eexinzhang at scut.edu.cn](mailto:eexinzhang@scut.edu.cn?subject=%E7%94%B3%E8%AF%B7%E5%8A%A0%E5%85%A5%E5%AE%9E%E9%AA%8C%E5%AE%A4)，邮件主题请注明 **申请加入实验室**。 😃
    design:
      columns: '1'
      # background:
      #   color: white

  - block: markdown
    content:
      title:
      subtitle:
      text: |
        {{% cta cta_link="./people/" cta_text="实验室成员 →" %}}
    design:
      columns: '1'
---
