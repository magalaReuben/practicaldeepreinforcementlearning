# Practical Deep Reinforcement Learning

A hands-on course in deep reinforcement learning, taught in Jupyter notebooks. It starts with what an agent and a reward are, and builds up to Q-learning, deep Q-networks, policy gradients, actor-critic methods and PPO.

Most lectures pair a **notes** notebook, which explains the idea, with one or more **code** notebooks, where you train an agent. The code notebooks open in Google Colab, so there is nothing to install on your computer.

## Course outline

| Lecture | Topic | Notes | Code |
|---|---|---|---|
| 1 | Introduction to reinforcement learning | [Introduction](Lecture1/IntroductionToDeepReinforcementLearning.ipynb) | [Lunar Lander with PPO](Lecture1/LunarLander.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/magalaReuben/practicaldeepreinforcementlearning/blob/main/Lecture1/LunarLander.ipynb) |
| 2 | Q-learning | [Introduction to Q-learning](Lecture2/IntroductionToQLearning.ipynb) | [Frozen Lake](<Lecture2/IntroductonToQLearning(FrozenLake).ipynb>) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/magalaReuben/practicaldeepreinforcementlearning/blob/main/Lecture2/IntroductonToQLearning%28FrozenLake%29.ipynb)<br>[Taxi](<Lecture2/IntroductonToQLearning(Taxi).ipynb>) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/magalaReuben/practicaldeepreinforcementlearning/blob/main/Lecture2/IntroductonToQLearning%28Taxi%29.ipynb) |
| 3 | Deep Q-learning | [Deep Q-learning with Atari](Lecture3/DeepQLearningWithAtari.ipynb) | [DQN from scratch in PyTorch](Lecture3/DeepQLearningPytorch.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/magalaReuben/practicaldeepreinforcementlearning/blob/main/Lecture3/DeepQLearningPytorch.ipynb) |
| 4 | Policy gradients | [Policy-based methods](Lecture4/PolicyBasedMethods.ipynb) | [REINFORCE on CartPole](Lecture4/PolicyGradientPytorch.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/magalaReuben/practicaldeepreinforcementlearning/blob/main/Lecture4/PolicyGradientPytorch.ipynb)<br>[Policy network starter](Lecture4/PolicyGradientCopterPytorch.ipynb) (unfinished: write the training loop yourself) |
| 5 | Actor-critic methods | [Actor-critic methods](Lecture5/ActorCriticMethods.ipynb) | [A2C on a robot arm](Lecture5/A2C.ipynb) (PandaReachDense) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/magalaReuben/practicaldeepreinforcementlearning/blob/main/Lecture5/A2C.ipynb) |
| 6 | Proximal Policy Optimization | [PPO](Lecture6/ppo.ipynb) | Lecture 1's Lunar Lander notebook already uses PPO. Go back to it once you know how it works. |

## What you will build

- **Lunar Lander:** an agent that learns to land, first with PPO from Stable-Baselines3, then with a deep Q-network written in PyTorch.
- **Frozen Lake and Taxi:** two small worlds solved with a Q-table, with no neural network.
- **CartPole:** a policy network trained with REINFORCE.
- **Panda robot arm:** an arm that learns to reach a target with A2C.

## Before you start

You should be comfortable with Python and NumPy. From Lecture 3 on, some PyTorch helps. You don't need any reinforcement learning experience.

## How to use the course

1. Follow the lectures in order: each builds on the one before.
2. Read the notes notebook first.
3. Open the code notebook in Colab. For Lectures 3 to 5, a GPU can help: **Runtime → Change runtime type → GPU**.
4. Run the cells from top to bottom. The first cells install what the notebook needs.
5. Change a hyperparameter, such as the learning rate or the discount factor, and see what happens to the reward.

## If something doesn't run

The notebooks were written in early 2024, and some libraries have changed since:

- **`LunarLander-v2` not found:** newer versions of Gymnasium replaced it with `LunarLander-v3`. Change the name, or install an older version with `pip install "gymnasium[box2d]<1.0"`.
- **`pickle5` or `tqdm.notebbok` fails to install (Lecture 2):** skip those lines. Python already includes `pickle`, and `tqdm` covers the other.
- **Different scores:** training is random, so your rewards won't match the saved outputs exactly.

## Tools

[Gymnasium](https://gymnasium.farama.org/) · [Stable-Baselines3](https://stable-baselines3.readthedocs.io/) · [PyTorch](https://pytorch.org/) · [panda-gym](https://panda-gym.readthedocs.io/)

## Read next

[Group Relative Policy Optimisation (GRPO): the reinforcement learning algorithm behind DeepSeek](https://medium.com/@magalareuben60/group-relative-policy-optimisation-grpo-the-reinforcement-learning-algorithm-behind-deepseek-954588a0ba07), my article on where these ideas went next in language models.

## Credits

Some diagrams in the notes come from the [Hugging Face Deep Reinforcement Learning Course](https://huggingface.co/learn/deep-rl-course), which is a great companion to this one.

## Author

**Reuben Magala** · [magala.site](https://magala.site) · [GitHub](https://github.com/magalaReuben)

Found a mistake? Open an issue or a pull request.
