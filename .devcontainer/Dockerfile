# ベースイメージ : Ubuntu 22.04 LTS
FROM ubuntu:22.04

# apt の対話的な質問を出さない（ビルド中だけ有効）
ARG DEBIAN_FRONTEND=noninteractive

# 日本語ロケールとフォントのインストール
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    locales \
    fonts-noto-cjk && \
    locale-gen ja_JP.UTF-8 && \
    rm -rf /var/lib/apt/lists/*

ENV LANG=ja_JP.UTF-8 \
    LANGUAGE=ja_JP:ja \
    LC_ALL=ja_JP.UTF-8

# タイムゾーンの設定（ROS 2インストールに必要）
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    tzdata && \
    ln -fs /usr/share/zoneinfo/Asia/Tokyo /etc/localtime && \
    dpkg-reconfigure -f noninteractive tzdata && \
    rm -rf /var/lib/apt/lists/*

# ROS 2 Humble のリポジトリ追加と必須ツールのインストール
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    software-properties-common \
    curl \
    gnupg2 && \
    curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu jammy main" | tee /etc/apt/sources.list.d/ros2.list > /dev/null && \
    rm -rf /var/lib/apt/lists/*

# ROS 2本体(Desktop版)とビルドツール等のインストール
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    ros-humble-desktop \
    python3-colcon-common-extensions \
    python3-rosdep \
    python3-pip \
    git \
    build-essential && \
    rm -rf /var/lib/apt/lists/*

# データ解析用の Python ライブラリ
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    python3-pandas \
    python3-matplotlib \
    python3-scipy \
    python3-seaborn \
    python3-sklearn \
    python3-tqdm \
    python3-yaml \
    python3-ipykernel && \
    rm -rf /var/lib/apt/lists/*

# 地形の高さの格子（grid_map）のメッセージ・変換・RViz の表示
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    ros-humble-grid-map-msgs \
    ros-humble-grid-map-ros \
    ros-humble-grid-map-rviz-plugin && \
    rm -rf /var/lib/apt/lists/*
#   grid-map-msgs        : grid_map_msgs/GridMap（Unity が送る /d37pxi_24/soil_state の型）
#   grid-map-ros         : GridMap のメッセージと grid_map の変換（C++）
#   grid-map-rviz-plugin : RViz2 で GridMap を面として表示する

# 開発・デバッグ用のツール
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    jq \
    tree \
    less \
    vim \
    htop \
    iputils-ping \
    net-tools && \
    rm -rf /var/lib/apt/lists/*
#   jq                 : JSON・JSON Lines（episodes.jsonl）をターミナルで見る
#   tree               : フォルダの構成を表示する
#   less、vim          : ログやファイルをターミナルで見る・直す
#   htop               : CPU・メモリの使用状況を見る（耐久試験など）
#   iputils-ping、net-tools : Unity（ROS-TCP）との通信の確認

# matplotlib で日本語を表示できるようにする（フォントは上で入れた Noto CJK）
RUN mkdir -p /root/.config/matplotlib && \
    echo "font.family: Noto Sans CJK JP" > /root/.config/matplotlib/matplotlibrc

# rosdepの初期化
RUN rosdep init && rosdep update

# ROS 2の環境変数を自動で読み込む設定
RUN echo "source /opt/ros/humble/setup.bash" >> /root/.bashrc