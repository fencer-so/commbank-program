using Xunit;
using Moq;
using System.Collections.Generic;
using System.Threading.Tasks;
using CommBank.Controllers;
using CommBank.Services;
using CommBank.Models;

namespace CommBank.Tests
{
    public class GoalControllerTests
    {
        [Fact]
        public async Task GetForUser_ReturnsGoals_WhenGoalsExist()
        {
            // Arrange
            var userId = "user123";

            var mockGoals = new List<Goal>
            {
                new Goal { Id = "1", UserId = userId, Name = "Goal 1", Icon = "🔥" },
                new Goal { Id = "2", UserId = userId, Name = "Goal 2", Icon = "🎯" }
            };

            var goalServiceMock = new Mock<IGoalsService>();
            goalServiceMock
                .Setup(s => s.GetForUserAsync(userId))
                .ReturnsAsync(mockGoals);

            var userServiceMock = new Mock<IUsersService>();

            var controller = new GoalController(
                goalServiceMock.Object,
                userServiceMock.Object
            );

            // Act
            var result = await controller.GetForUser(userId);

            // Assert
            Assert.NotNull(result);
            Assert.Equal(2, result.Count);
        }
    }
}